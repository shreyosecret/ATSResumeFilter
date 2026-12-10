# ATS Simulator, Explained From Scratch

A guide to the whole project, from reading the file to shipping the app.

The ATS Simulator takes a resume and a job post and shows what an applicant tracking system (ATS) would do with them: read the file, split it into sections, pull out facts, check the job's must-haves, score the match and rank you against other applicants. This guide walks that path one step at a time, assuming no background, and shows the math each step uses.

## 0. The big picture

An ATS is the software a company uses to collect job applications. When you upload a resume, it does three things that are well documented: it **parses** the file (turns it into fields like name, school, degree), it **screens** with knockout rules (for example "must graduate by June 2026"), and it lets recruiters **search and rank** applicants. There is no proof of a magic robot that rejects 75% of people; scores only put people in order, and a human decides.

This project copies those three behaviors with simple, open methods, then runs experiments to see which resume choices actually change the result. It is a model of documented behavior, not a copy of Workday, Greenhouse or any real product.

**The path a resume takes in the app** (file `ats_sim/report.py`, function `Analyzer.analyze`):

1. **Read the file.** Get the text out of the PDF or Word file (section 1).
2. **Rebuild lines.** Join lines the PDF broke apart, and measure how each line looks (section 2).
3. **Find sections.** Decide which lines are Education, Experience, Skills and so on, either with a list of known headings (section 3) or with a small neural network (section 4).
4. **Pull out facts.** Email, phone, degree, school, graduation date, GPA, skills, jobs (section 5).
5. **Read the job post.** Find its must-haves and nice-to-haves (section 6).
6. **Screen.** Check the knockout rules against the facts: PASS, REJECT or REVIEW (section 6).
7. **Score.** Measure how well the resume matches the post, four different ways (section 7).
8. **Rank.** Compare your score with 252 other resumes and give a rank and percentile (section 8).
9. **Cross-check.** Run two outside parsers and let all three vote (section 9), and look at the page as a picture to catch text the ATS cannot see (section 10).
10. **Warn.** List the parsing risks found along the way (section 11).

```
 resume file ──> 1 read ──> 2 lines and shape ──> 3/4 sections ──> 5 facts
                                                                   │
 job post ──> 6 required skills, knockout rules ──> 6 screen <─────┘
                                                      │
                                    7 score ──> 8 rank among 252
 side checks: 9 OpenResume and pyresparser vote, 10 visual check (OCR), 11 risk warnings
```

The numbers match the sections below. The screen step matters most because it is where a reading mistake can reject a qualified person before any score is computed.

Sections 12 and 13 cover how each claim was tested and how the app is built and shipped. Section 14 is a glossary; any word in bold that you do not know is there.

**One idea to hold onto the whole way:** a computer does not see a resume the way you do. You see a page. The ATS sees a long list of letters with positions. Almost every problem in this project comes from the gap between those two views.

## 1. Reading the file

A PDF does not store sentences. It stores drawing instructions: "put the letter B at x = 72, y = 120, in Helvetica, 10.9 points, black". There are no spaces, no lines and no paragraphs, only letters with positions. Everything else has to be guessed. (File: `ats_sim/parser.py`, using the library **pdfplumber**.)

**Coordinates.** A PDF page is measured in **points**; 1 point = 1/72 inch, so a US Letter page is 612 wide and 792 tall. Each letter has a box: `x0` (left edge), `x1` (right edge), `top` and `bottom`.

### Guessing spaces

Two letters belong to the same word if the gap between them is small. The question is: how small? Call the gap g (the next letter's x0 minus this letter's x1) and the font size s.

```latex
\text{same word} \iff g \le 0.15 \cdot s
```

Why 0.15? A space in most fonts is about a quarter of the font size (0.25 s), and letters inside a word sit almost touching (g near 0). A cut at 0.15 s sits between the two.

The library's default was a fixed 3 points, and that broke a real resume. In tightly set 10.9-point text the spaces were 2.8 points wide. Since 2.8 < 3, every space was treated as "same word", giving "Builtasurvivalmodelofpatentabandonment". With the new rule the cut is 0.15 × 10.9 = 1.64 points, and 2.8 > 1.64, so the spaces come back. This rule is the constant `WORD_GAP` and is used in every text read in the project.

### Two ways to choose the reading order

After words come lines, and then the order to read them in. The project has two readers on purpose:

- **Naive:** read top to bottom, left to right, across the whole page. This is what many simple ATS readers do. On a two-column resume it reads across both columns at once, mixing a line of Education with a line of Experience.
- **Layout-aware:** first find tables and boxes and read each as one block, then look for a **gutter** (an empty vertical strip between two columns) and read the left column fully before the right.

### How the gutter is found

Try every vertical line x from 15% to 85% of the page width, 2 points apart. For each one count:

- **cross(x):** the words the line passes through (with 4 points of padding on each side);
- **left(x)** and **right(x):** the words fully on each side.

Keep only lines with at least 15% of all N words on each side (a real column holds real text), and pick the one that crosses the fewest words:

```latex
x^{*} = \arg\min_{x} \; \text{cross}(x) \quad \text{subject to} \quad \min(\text{left}(x), \text{right}(x)) \ge 0.15\,N
```

Accept it only if cross(x\*) ≤ 0.01 N, so at most 1% of words may touch it (noise). Single-column text always has lines running across the middle, so it never passes.

Two extra checks stop false columns:

- **Right-aligned dates are not a column.** Dates set flush right share a right edge but have ragged left edges; a real text column is the opposite. With σ meaning the **standard deviation** (how spread out numbers are) of the rows' edges on the right side, the right side is rejected as a column when

```latex
\sigma(\text{right edges}) < 0.5 \cdot \sigma(\text{left edges})
```

- **A gutter never cuts a sentence.** If any row has a word sitting across the line, or words on both sides closer than 8 points (normal word spacing, not column spacing), it is rejected.

### Word files and hidden text

A Word (.docx) file is easier: it stores real paragraphs and tables. The naive reader takes body paragraphs and table cells in order but, like many simple readers, never looks inside **text boxes**, so anything in a text box is invisible to it. The layout-aware reader reads each text box right after the paragraph it is attached to.

For the keyword-stuffing experiment there is also an option to drop invisible letters: anything smaller than 4 points, or white (each color channel ≥ 0.95 on a 0 to 1 scale). The normal parser keeps them, as most real parsers do, which is exactly why hidden white text can fool a keyword scorer (section 12).

## 2. Rebuilding lines and measuring their shape

A PDF stores each visual line separately. A bullet that wraps onto a second line becomes two unrelated lines, so "Built a dashboard used by 40 / users" looks like two items, and the second half ("users") has no clue in it about which section it belongs to. The geometry reader (`ats_sim/learn/geometry.py`) glues such lines back together, then describes how every line looks with 20 numbers.

### When is a line the continuation of the one above?

Think about how a word processor wraps text: it moves a word to the next line **only if it does not fit** on the current one. So we can test it backwards. Let:

- x₁ = where the line above ends (its right edge),
- s = the font size, so a space is about 0.25 s wide,
- w = the width of the first word on this line,
- R = the right edge of the column (the furthest any line in that column reaches).

If that first word could have fit after the line above, the writer chose to start a new line, so it is a new item. It is a wrap only when it would not have fit:

```latex
x_1 + 0.25\,s + w \; > \; R - 2
```

The other conditions are common sense, all in points:

1. The vertical gap from the line above is at most 0.6 s (normal line spacing, not a paragraph break).
2. Same size (within 0.6 points) and same boldness.
3. It starts where the text of the bullet above starts (between 3 points left and 12 points right of it), which handles a bullet's hanging indent.
4. It is not itself a new item: no bullet glyph, no "Label:" at the start, no contact detail (email, link, phone), and it does not start with a past-tense verb like "Built" or "Designed" (bullets without a glyph usually start that way).
5. The line above does not end with a colon, and does not have a wide gap (more than 1.2 s between words), which marks a right-aligned date or place, so that line is complete.

When two lines are joined, a hyphen at the end of the first is removed if the second starts with a lowercase letter ("manage- ment" becomes "management").

On the author's real resume this one fix raised the network's line accuracy from 0.71 to 0.83, more than any other change in experiment 7.

### The 20 shape numbers per line

For each line the reader looks at every character's size, font name and color, and the line's position. To make lines comparable across resumes, sizes are measured against the **body size**, the **median** character size in the whole resume (the middle value when all sizes are sorted, so a few big headings do not pull it). The features include:

- **size\_ratio:** line size ÷ body size, capped at 3, then divided by 3 so it lies between 0 and 1;
- **bold, italic, colored:** the fraction of the line's characters with "Bold" or "Italic" in the font name, or a non-gray color;
- **x0, x1, width:** left edge, right edge and width as fractions of the page width;
- **gap\_above, gap\_below:** white space to the neighbors, in body-size units, capped at 4 and divided by 4;
- **letter\_spacing:** the average gap between letters ÷ size (letter-spaced headings like "E X P E R I E N C E" score high);
- **right\_aligned, centered, rule\_below, shaded, in\_table, in\_box, indent\_change** and a few more yes/no flags.

Why squeeze everything into 0 to 1? A neural network multiplies each input by a weight and adds them up. If one input ran from 0 to 600 (raw points) and another from 0 to 1, the big one would drown the small one before training even started. Scaling puts them on equal footing.

Two features were deliberately removed: page number and height on the page. Every training resume was one page, so those numbers never changed during training, the network never learned what to do with them, and on page 2 of a real resume they pushed every line toward "experience" (experiment 7, section 12).

## 3. Finding sections with a list of headings

The simple parser finds sections the way many real systems are documented to: it keeps a fixed list of heading words and starts a new section whenever a line **is exactly** one of them. (File: `ats_sim/parser.py`, `SECTION_HEADINGS` and `split_sections`.)

**The steps:**

1. **Normalize** each line: trim spaces, make it lowercase, drop a trailing colon, squeeze repeated spaces. "  WORK EXPERIENCE: " becomes "work experience".
2. **Look it up** in the list. About 50 phrases map to 9 sections, for example "work history", "employment" and "relevant experience" all map to *experience*; "technical skills" and "core competencies" map to *skills*.
3. **If it matches,** switch the current section. If not, add the line to the current section. Everything before the first heading goes into a *header* section.

That is all. No grammar, no meaning, just exact matches. The name is found the same naive way: the first non-empty line, if it has 2 to 4 words that each start with a capital letter and it is not a heading, email or phone.

**Why it is fragile, with real examples from the experiments:**

- **A heading must be alone on its line.** In a table layout the label and its content share a line ("EDUCATION B.S. in Computer Science"), so the line is not exactly "education" and no section is ever found. That is why every table PDF scored 0.37 field F1 in every template: only name, email, phone and GPA, which are searched in the whole text, survive.
- **Unknown words are invisible.** "Skills & Certifications", "Highlights", "Toolbox" or "Where I have worked" are not in the list, so their lines are filed under whatever section came before. On 2,482 real resumes only 68% of heading lines were in the list; the most common misses were Highlights, Accomplishments and Additional Information.
- **Order matters.** A two-column PDF read across the page interleaves sections, so a job date can land inside Education and be read as the graduation date.

The layout-aware parser (section 1) uses exactly the same heading list and field rules; only the reading order changes. That design is deliberate: any difference between the two parsers in an experiment is caused by reading order alone, nothing else. Scientists call this **controlling a variable**.

The weakness of the list is the reason for the learned parser in the next section, which guesses a line's section from clues instead of an exact match.

## 4. The learned parser: a small neural network

Instead of matching exact heading words, this parser looks at each line and **guesses** its label from clues, the way you would: a line under "Toolbox" that lists "Python, SQL, Git" is probably skills, even though "Toolbox" is in no list. (Files: `ats_sim/learn/tagger.py`, `labels.py`, `store.py`.)

Each line gets one of 9 labels: name, contact, heading, summary, education, experience, projects, skills, other. That makes this a **classification** problem: the input is a line, the output is one of 9 classes.

### Step A: turn a line into numbers (features)

A network only understands numbers, so each line becomes a long list of numbers called a **feature vector**. Here it has 24,656 entries, built from five groups:

1. **The line's letters,** as **character n-grams**: every run of 2, 3 or 4 letters inside each word. "python" gives "py", "yt", "pyt", "pyth", and so on. Pieces of words survive typos and plurals better than whole words.
2. **The nearest heading above it**, in the same n-gram form. This is the strongest clue: a line inside the "Toolbox" section inherits "Toolbox".
3. **The words of the line before and the line after.**
4. **20 hand-made clues:** position in the resume, share of capital letters, does it contain an email, a phone, a link, a date, a year, a bullet, a "|", end with a colon, how many commas, how many digits, how far below the last heading, and so on.
5. **The 20 shape numbers** from section 2 for the line and its two neighbors (60 numbers). In the app's default text-only mode these are set to zero; experiment 7 explains why.

**The hashing trick.** There are millions of possible n-grams, too many to give each its own slot. So each n-gram is run through a **hash function** (a fixed scrambler that turns any text into a big number), and the slot is the remainder after dividing by the number of slots:

```latex
\text{slot}(g) = \text{hash}(g) \bmod 2^{13} = \text{hash}(g) \bmod 8192
```

The value in that slot counts how often the n-gram appears. Two different n-grams occasionally land in the same slot (a **collision**), which adds a little noise but saves a huge amount of memory and never needs a dictionary. Groups 1 and 2 get 8,192 slots each; groups 3 and 4 get 4,096 each.

### Step B: the network

The network is a **multi-layer perceptron** (MLP) with one hidden layer of 64 units. Write the feature vector as x (24,656 numbers).

**Hidden layer.** Each of the 64 units takes a weighted sum of all inputs plus a bias, then applies **ReLU**, which keeps positive numbers and turns negatives into 0:

```latex
h = \text{ReLU}(W_1 x + b_1), \qquad \text{ReLU}(t) = \max(0, t)
```

W₁ is a grid of 64 × 24,656 weights. Without ReLU, stacking layers would collapse into one big weighted sum; the bend at 0 is what lets the network learn curved, "if this and that" patterns.

**Output layer.** Nine scores, one per label, then **softmax** turns them into probabilities that are positive and add up to 1:

```latex
z = W_2 h + b_2, \qquad p_k = \frac{e^{z_k}}{\sum_{j=1}^{9} e^{z_j}}
```

Tiny example with three labels: scores z = (2, 1, 0). Then e² = 7.39, e¹ = 2.72, e⁰ = 1, total 11.11, so p = (0.67, 0.24, 0.09). The biggest score wins, and the gaps tell you how sure the network is. The app shows that top probability as the line's confidence and colors lines under a threshold orange in *Teach the model*.

In total the network has 24,656 × 64 + 64 + 64 × 9 + 9 = about 1.58 million numbers to learn.

### Step C: how it learns

**The loss.** For one line whose true label is y, the network is penalized by the **cross-entropy**:

```latex
L = -\log p_y
```

If it gave the right label probability 1, the loss is −log 1 = 0. If it gave it 0.1, the loss is −log 0.1 = 2.3. Being confidently wrong costs a lot. A small extra penalty, α times the sum of squared weights with α = 0.0001 (**L2 regularization**), keeps weights from growing huge and memorizing noise.

**Gradient descent.** The **gradient** says, for every weight, which direction and how strongly a tiny change would increase the loss. Training repeatedly nudges every weight a small step the other way:

```latex
w \leftarrow w - \eta \, \frac{\partial L}{\partial w}
```

η (the **learning rate**) is 0.002. The gradients for all 1.58 million weights are computed at once by **backpropagation**, which is the chain rule from calculus applied layer by layer from the output back to the input. A handy fact: for softmax with cross-entropy, the gradient at the output scores is simply p − (the true answer as a one-hot vector), "what you said minus what was right".

The exact optimizer is **Adam**, a version of gradient descent that keeps a running average of recent gradients for each weight and scales each step by how noisy that weight's gradient has been. Lines are fed in **mini-batches** of 64, and one pass over all training lines is an **epoch**; the starting model trains for 8 epochs.

### Step D: where the training labels come from

Nobody labeled thousands of lines by hand. The synthetic resumes are rendered from known personas, so each extracted line can be matched back to the source line it came from: take the line's words, find the source line that contains the biggest share of them (at least half), and copy that line's label. The real LiveCareer resumes get labels from their own HTML section codes (section 12, experiment 9). The shipped starting model learned from about 3,300 synthetic files plus 90 real resumes.

### Step E: reading a resume (two passes)

The heading clue needs to know which lines are headings, which is part of what the network is predicting. So it runs twice: first with a rough guess (a line is a heading if it is in the list, or is 1 to 5 words in all capitals with no digits or punctuation), then again using the headings the network itself found in pass one. Each line takes the label with the highest probability.

### Step F: learning from your corrections

In *Teach the model* you fix wrong labels and click *Confirm and teach*. The network then trains on that one resume, but carefully:

- your resume's lines are repeated 3 times, so they count;
- they are mixed with a random sample of earlier lines, 4 times as many as your resume has, drawn from a **replay buffer** of the last 30,000 lines it learned from;
- it takes 6 epochs of small steps on that mix.

The replay mix prevents **catastrophic forgetting**: a network trained only on the newest example tends to overwrite what it knew. In experiment 5, accuracy on the original template stayed at 0.99 after learning each new one.

It never learns from its own guesses (that drifted and sometimes got worse in experiment 5) and never sees a score or hiring outcome, so it cannot learn who is a "good" candidate, only where sections are.

## 5. Pulling out facts

Once the lines are sorted into sections, small text patterns pick out the facts. Every parser in the project (simple, layout-aware, learned) uses these same rules, so a difference between parsers always comes from the sections, not from the rules. (File: `ats_sim/parser.py`, `parse_with_sections`.)

### Regular expressions in one minute

A **regular expression** (regex) is a pattern that describes text. A few pieces cover everything here:

| Piece | Means | Example |
| --- | --- | --- |
| `\d` | any digit | `\d\d\d` matches 555 |
| `[A-Z]` | any one of these letters | `[A-Z]` matches Q |
| `+` | one or more of the thing before | `\d+` matches 2026 |
| `?` | the thing before is optional | `-?` matches "-" or nothing |
| `{2,}` | at least 2 of the thing before | `[a-z]{2,}` matches com |
| `\b` | a word boundary | `\bGPA\b` will not match "GPAs" |
| `( )` | a group to capture | the part you want to keep |

### Each field

- **Email:** `[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}`, read as "letters or symbols, an @, a domain, a dot, at least 2 letters". Searched in the whole text.
- **Phone:** an optional +1, then 3 digits (maybe in brackets), 3 digits and 4 digits, with optional spaces, dots or dashes between. Whole text.
- **GPA:** the word GPA, an optional colon or dash, then a number like 3.85 (a digit 0 to 4, a dot, 1 or 2 digits). A GPA written without the word "GPA" is missed, which is why GPA recall on the JSON Resume themes was only 0.06.
- **Degree level:** checked in order Ph.D., then master's (M.S., MSc, M.Eng.), then bachelor's (B.S., BSc, B.A.), inside the education section only. Levels are ranked BA = BS = 1, MS = 2, PhD = 3 so a rule like "bachelor's or higher" becomes a number comparison.
- **Field of study:** the capitalized words after the word "in" that follows the degree, so "B.S. in Mechanical Engineering" gives Mechanical Engineering. "Bachelor of Science, Mechanical Engineering" has no "in", so no field is found. That single wording habit cost several templates their field of study.
- **School:** capitalized words around University, College, Institute or Polytechnic, plus "of ..." after it, with trailing words like "Expected" or "GPA" cut off.
- **Graduation date:** every month-year ("May 2026", "05/2026") in the education section, written as year-month ("2026-05"), and the **latest** one wins. Writing dates as year-month has a neat property: comparing them as plain text gives the same answer as comparing them as dates, so "2026-05" < "2026-06" works directly.
- **Skills:** the skills section's text, with labels like "Languages:" removed, split at commas, semicolons, bullets and bars.
- **Experience:** every line in the experience section that has a date range ("Jun 2024 – Aug 2024", "05/2023 to Present"). The text before the dates is split at "|" into title and company, or at " at " ("Intern at Acme").

### Why such simple rules?

They model a basic ATS on purpose. Real commercial parsers are smarter, but the experiments need a parser whose behavior is fully known, so every failure can be traced to a cause: a missing "in", a date style, a heading word. Section 12 shows that with perfect sections these rules reach a **ceiling**: on the 54 JSON Resume themes, even perfect section labels only give field F1 0.55, so the remaining errors are in these rules, not in section finding.

## 6. Reading the job post and screening

The job post is read twice: once for the **skills** it asks for (which feed the scores) and once for the **screening rules** (which can reject you outright). (Files: `ats_sim/jd.py`, `jd_rules.py`, `knockout.py`, `skills.py`.)

### Skills the post asks for

1. **Split the post into parts** with its own heading list: Requirements ("must have", "basic qualifications"), Preferred ("nice to have", "bonus"), Responsibilities, About.
2. **Skip rule lines.** Lines mentioning a degree, GPA, graduation, authorization or sponsorship go to the screening rules, not the skill list.
3. **Find curated skills.** A hand-written list of 64 skills (`data/skills.json`), each with aliases ("ML" for machine learning) and sometimes a broader skill ("Onshape" is narrower than CAD). Each skill must match as a whole token: "R" must not match inside "React", and "C++" must keep its plus signs. Terms of one or two letters are case-sensitive, so "ML" will not match the word "ml".
4. **Required or preferred?** A skill under Requirements is required, unless a cue like "ideally", "a plus" or "preferred" appears earlier in the same line, which demotes it. Skills under Preferred or Responsibilities are preferred.
5. **Alternatives.** "Python or MATLAB" puts both in one group: having either one satisfies it.
6. **Extra terms from grammar.** The **spaCy** language library finds **noun phrases** ("process validation", "finite element models") in the requirement lines. Vague ones are dropped (single common words like "data", or phrases ending in "experience", "skills", "knowledge"). These are **uncurated** terms and count half as much in scoring.

### Screening rules from a pasted post

A real ATS gets these from form questions a recruiter sets up. A pasted post only has sentences, so `jd_rules.py` reads the common phrasings, and every rule it finds is shown with the sentence it came from so you can check it:

- **Degree level:** "Bachelor's", "B.S.", "four-year degree", "Master's", "Ph.D."; the lowest one mentioned becomes the minimum.
- **Field of study:** the capitalized words after "in" ("in Mechanical, Aerospace or Civil Engineering"). If the sentence also says "or a related field" or "equivalent", the field list is **shown but not enforced**, because a person decides what counts as related.
- **GPA:** "minimum GPA of 3.0", "3.0/4.0 GPA".
- **Graduation:** "graduating between December 2025 and June 2026", "by May 2026", "Class of 2026". In a deadline, seasons become months (spring = May, summer = August, fall and winter = December); "graduating in Spring 2027" becomes the range March to June 2027.
- **Work authorization** and **no visa sponsorship**, from phrases like "authorized to work" or "unable to sponsor".

It is deliberately cautious: anything it cannot read confidently is left out rather than guessed. Text pasted from a PDF also gets its wrapped lines joined first, so "or a related" on the next line stays attached to its degree.

### The knockout decision

Each rule gives **pass**, **fail** or **missing** (the parser could not find the fact). Then:

1. If any rule **fails**, the result is **REJECT**, with the reasons listed.
2. Otherwise, if any fact is **missing**, the result depends on a policy: **REVIEW** (a human looks; the default), REJECT (strict) or PASS (lenient).
3. Otherwise **PASS**.

Work authorization always comes from your answers, never from the resume, because no parser can know it.

**Why this matters so much:** the knockout reads what the parser extracted, as a pre-filled application form would if you did not correct it. So a parsing failure can reject a qualified person. In experiment 1, under the strict policy, a table layout got all 9 qualified candidate-job pairs rejected in three templates, simply because the degree or graduation date could not be read. Scores never had a chance to matter.

## 7. Scoring the match, four ways

Every scorer turns (resume, job post) into one number from 0 to 1. Scores are only comparable within the same scorer: a keyword score of 0.6 and an embedding score of 0.6 mean different things. The app shows three; the fourth (SkillNer) is used in the experiments. (Files: `ats_sim/scorers.py`, `engines.py`.)

### 1. Keyword: did you use their exact words?

Each term from the post gets a weight w: required = 2, preferred = 1, and half that for uncurated noun phrases. A group of alternatives ("Python or MATLAB") counts once, with the biggest weight in it. The score is the share of total weight you hit:

```latex
\text{keyword} = \frac{\sum_{\text{terms found}} w_t}{\sum_{\text{all terms}} w_t}
```

Example: required Python (2) and SQL (2), preferred Docker (1). A resume with Python and Docker scores (2 + 1) ÷ 5 = 0.6.

"Found" means present at least once, as a whole token, exactly as written. Saying Python ten times scores the same as once. Writing "ML" when the post says "machine learning" scores zero for that term. A reference version, **keyword + taxonomy**, also accepts curated aliases and narrower tools ("Onshape" counts for CAD); it is used only to measure how much synonyms cost.

### 2. TF-IDF: word overlap, weighted by rarity

TF-IDF turns a document into a long list of numbers, one per word or two-word phrase, then compares the lists. Two ideas:

- **Term frequency (TF):** how many times the term appears in this document.
- **Inverse document frequency (IDF):** how rare the term is across the whole pool. A word in every resume ("team") tells you nothing; a rare one ("bioreactor") tells you a lot.

With n documents in the pool and df(t) of them containing term t, the library used here (scikit-learn) computes

```latex
\text{idf}(t) = \ln\frac{1+n}{1+\text{df}(t)} + 1, \qquad \text{tfidf}(t, d) = \text{tf}(t, d)\cdot\text{idf}(t)
```

The +1s keep the numbers finite and positive. Common English words ("the", "and") are removed first. Each document's list of numbers is a **vector**, and it is scaled to length 1.

**Cosine similarity.** Two vectors point in some directions; the cosine of the angle between them measures how alike the directions are: 1 = same direction, 0 = nothing in common.

```latex
\cos\theta = \frac{a \cdot b}{\lVert a\rVert\,\lVert b\rVert} = \frac{\sum_i a_i b_i}{\sqrt{\sum_i a_i^2}\,\sqrt{\sum_i b_i^2}}
```

Since both vectors already have length 1, the score is just the **dot product**, Σ aᵢbᵢ: multiply matching entries and add. Tiny example: post = (python 0.8, sql 0.6), resume = (python 0.6, excel 0.8). Only python is shared, so the score is 0.8 × 0.6 = 0.48.

The IDF weights are learned once from the pool plus the posts and then frozen, so scoring a new resume never changes how other resumes score. Because TF counts repeats, repeating a keyword raises this score, which is why TF-IDF is easy to stuff (section 12).

### 3. Embedding: closeness of meaning

An **embedding** is a list of numbers that represents what a sentence means. The model here, **all-MiniLM-L6-v2**, turns any sentence into 384 numbers so that sentences with similar meaning get nearby vectors: "built ML models" and "trained machine learning models" land close together even though they share almost no words.

How it works inside, briefly: the sentence is cut into **tokens** (word pieces), each token starts as a vector, and 6 **transformer** layers let every token look at every other token and update itself (that is how "bank" can mean river or money depending on its neighbors). The token vectors at the end are averaged (**mean pooling**) and scaled to length 1.

The model only reads 256 tokens at a time and silently ignores the rest. A full resume is longer, so the project:

1. splits the text into lines, merging short ones until each chunk has at least 4 words and cutting long ones at 40 words;
2. embeds each chunk;
3. averages all chunk vectors into one resume vector, and scales it to length 1.

The post gets the same treatment, and the score is the cosine of the two, floored at 0:

```latex
\text{embedding} = \max\!\left(0,\; \frac{1}{|C_r|}\sum_{c \in C_r} e(c) \;\cdot\; \frac{1}{|C_j|}\sum_{c \in C_j} e(c)\right) \text{ (each average rescaled to length 1)}
```

In the desktop app the same model runs through **onnxruntime** instead of PyTorch: identical weights and output (within 0.0000002) at a fraction of the download size. If the model cannot load at all, a labeled fallback (LSA: TF-IDF squeezed to 100 dimensions by **SVD**) keeps the app working, and every result says which backend was used.

### 4. SkillNer: a 31,000-skill dictionary

**SkillNer** finds skills from the EMSI/Lightcast open skills list (31,278 skills) in any text. The score is the share of the post's SkillNer skills that it also finds in your resume:

```latex
\text{skillner} = \frac{|S_{\text{job}} \cap S_{\text{resume}}|}{|S_{\text{job}}|}
```

(∩ means "in both", and |S| means "how many".) The big dictionary knows that FEA is finite element analysis, so it halves the synonym penalty, but it also matches noise ("B.S." as a programming language called B). The desktop app uses spaCy's medium English model for it, which found 88% of the same skills as the large model at a fraction of the size.

### The trade-off in one table

| Scorer | Fooled by synonyms? | Fooled by a pasted keyword list? | Stable when you reword a bullet? |
| --- | --- | --- | --- |
| Keyword | Yes, −20% | Yes, 100% | Yes, never moved |
| TF-IDF | Yes, −16% | Yes, 88% | Mostly |
| Embedding | No, −0.3% | No for a list, 42% for a pasted job post | Least stable |
| SkillNer | Half, −10% | Yes, 100% | Yes |

No scorer wins on everything. Exact matching is stable but blind to synonyms; embeddings understand synonyms but move when you add filler. Section 12 has the details.

## 8. Ranking: where you stand among 252 others

A score alone means little; 0.41 could be great or poor. What a recruiter sees is order. So the app scores your resume against a fixed **pool** of other resumes and reports your rank. (File: `ats_sim/report.py`, `Analyzer`.)

**The pool has 252 resumes:**

- 16 fictional personas written for this project (rendered as clean single-column PDFs and parsed);
- 236 real resumes from the public LiveCareer dataset (license CC0, anonymized by its author), up to 50 from each of five categories: engineering, information technology, aviation, automobile and healthcare.

Every pool resume is scored once per job post and scorer and the scores are cached, so your analysis only scores your own resume.

**Rank.** Count how many pool resumes scored strictly higher than you, and add 1:

```latex
\text{rank} = 1 + \#\{\, o \in \text{pool} : s_o > s_{\text{you}} \,\}
```

Ties go in your favor (equal scores do not push you down). The total is 253, the pool plus you.

**"Top X%".** The app turns the rank into a percentage, rounded, never below 1%:

```latex
\text{Top}\ \% = \max\!\left(1,\ \text{round}\!\left(100\cdot\frac{\text{rank}}{253}\right)\right)
```

Rank 13 of 253 gives 100 × 13 ÷ 253 = 5.1, so "Top 5%". The bar under it fills to 1 − (rank − 1) ÷ (253 − 1), full at rank 1 and empty at last place.

**In the Screening view** (the recruiter's side, 16 personas), candidates rejected by a knockout get no rank at all; only those who passed or went to review are ranked. That mirrors the real order of events: knockouts first, then scores order whoever is left.

**Why the pool size matters.** With only 16 resumes, scores are spread out and a small edit rarely changes your rank. With 200+ real resumes, many score close together, so tiny changes move you further. In experiment 4 one generic bullet ("collaborated with cross-functional teams") moved embedding ranks by 0.6 places on average in the 16-resume pool but by 12.2 places in the 202-resume pool. Your rank depends on who else applied, which is also true in real life.

### Recruiter search (the Boolean search tab)

Recruiters often skip scores and just search, for example `(Python OR MATLAB) AND "GMP" NOT intern`. The search tab copies that (`ats_sim/search.py`). The query is read by a tiny **grammar**: NOT binds tightest, then AND (also implied between two words), then OR, and brackets override all of it, just like × before + in arithmetic. Quotes keep a phrase together, and `-word` means NOT. Each word matches as a whole token, ignoring case.

Resumes that satisfy the query are ranked by how often the wanted terms appear, but with **log damping** so repetition gives less and less:

```latex
\text{score} = \sum_{\text{terms with } c_t > 0} \left(1 + \ln c_t\right)
```

where cₜ is how many times term t appears. One mention is worth 1, three are worth 1 + ln 3 = 2.1, ten are worth 3.3. Saying a word ten times does not make you ten times better.

## 9. Other parsers and the vote

One parser's answer is one opinion. The app also runs two well-known open-source parsers on your file and combines the three answers. (Files: `ats_sim/engines.py`, `external/`, `scripts/build_engines.py`.)

**The two outside parsers:**

- **OpenResume** (license AGPL-3.0), a resume builder whose parser many students use to test "ATS readability". It finds headings by formatting (bold, capitals) rather than a word list, so unusual heading words hurt it less. Its own documentation says it handles single-column resumes only. It is written in TypeScript, so the app ships a copy of **Node.js** to run it. PDF only.
- **pyresparser** (license GPL-3.0), the most widely used Python resume parser. It needs an old Python (3.8) and an old spaCy (version 2), which cannot live in the same program as the app, so it ships as its own small program that the app calls.

Both run as **separate programs**: the app starts them, hands over the file, and reads their answer back as text. Their code is never mixed into the app's code, which keeps their licenses separate. Each answer is translated into the same fields (name, email, degree and so on), using this project's own rules for degrees and dates so all parsers are judged alike.

### The vote, field by field

Three parsers take part: layout-aware (listed first, so it wins ties), OpenResume, pyresparser.

**Single facts** (name, email, phone, degree, field, school, graduation date, GPA):

1. **Normalize** each answer so that equal things look equal: phone numbers to digits only, emails to lowercase, text to lowercase words with brackets removed. "(555) 123-4567" and "555.123.4567" now match.
2. **Count** how many parsers gave each normalized answer.
3. **The most votes wins.** On a tie, the parser listed first wins. If only one parser found the field at all, its answer is kept.

**Lists** (skills, jobs):

1. Start from the first parser that found any items, and keep all of them.
2. Add an item from another parser only if at least one other parser also has it.

Rule 2 stops one noisy parser from adding junk on its own. Two items count as "the same" when one's words are all inside the other's, with at most a couple of extra words (so "Python" and "Python (advanced)" match).

**Does voting help?** In the parser benchmark on 640 labeled resumes, the vote was best or tied-best in every layout (F1 on PDFs):

| Layout | Ours, simple | Ours, layout-aware | OpenResume | pyresparser | Vote |
| --- | --- | --- | --- | --- | --- |
| Single column | 0.81 | 0.81 | 0.85 | 0.53 | 0.90 |
| Two columns | 0.60 | 0.77 | 0.71 | 0.48 | 0.80 |
| Table | 0.33 | 0.75 | 0.42 | 0.51 | 0.82 |
| Text boxes | 0.53 | 0.80 | 0.68 | 0.51 | 0.81 |

It works because the parsers fail in different places: OpenResume is best at jobs but breaks on tables; ours handles tables and columns; when two agree, they are usually right. One honest caveat: the voting rule was written after seeing these numbers, so the vote's score is **in-sample** (measured on the same data that shaped it) and likely a bit optimistic.

**Agreement.** The app also shows, for each field, whether all parsers that found it agree. A field where they disagree is a field a real ATS might get wrong, which is worth checking on your resume.

The learned parser and the OCR parser (section 10) are shown beside the others but kept out of the vote, so the vote means the same thing no matter how much you have taught the network.

## 10. The visual check: what a person sees vs what the ATS reads

An ATS reads the text stored inside the PDF. A recruiter reads the picture on the screen. Usually they match. When they do not, you have a problem nobody warns you about: a skills graphic, a name drawn as a logo, or a scanned page is visible to people and invisible to the ATS. This check compares the two readings. (File: `ats_sim/visual.py`.)

### Step 1: draw the page

Each page (up to 4) is **rendered**, meaning turned into a picture, at scale 2: 2 × 72 = 144 dots per inch. This uses PDFium, the PDF engine inside Google Chrome.

### Step 2: read the picture with OCR

**OCR** (optical character recognition) reads text from an image. The app uses **RapidOCR**, which runs PaddleOCR's models (about 15 MB) through onnxruntime. It works in two stages: a detection network draws a box around each line of text, then a recognition network reads the letters inside each box. The lines are then sorted top to bottom (rows within 8 pixels count as one row) and left to right.

OCR was chosen over newer **vision-language models** (AI models that look at an image and write text) in experiment 8. Those models write plausible text instead of copying what is there ("Northwind Analytics" became "Northwest Analytics"), which is the one thing a reference reading must not do.

### Step 3: line up the two readings letter by letter

Both readings are reduced to lowercase letters and digits only, with spaces removed, and every letter remembers which word it came from. Call the stored text's letters E and the visible letters V. Python's `difflib.SequenceMatcher` then lines them up: it repeatedly finds the longest run of letters that appears in both, matches it, and does the same to the pieces left on either side. The result is a list of stretches that are equal, inserted (only in V), deleted (only in E) or replaced.

Why letters without spaces? Because the spaces are exactly what might be broken. Comparing letters first, then looking at word boundaries, finds both kinds of trouble.

### Step 4: what counts as a problem

**Coverage**, the share of visible letters also in the stored text:

```latex
\text{coverage} = \frac{\text{matched letters}}{|V|}
```

**Missing text:** a stretch of at least 12 letters that is on the page but not in the stored text. Shorter differences are ignored as OCR noise (it reads "|" as "I" and drops a letter now and then). A word also counts as missing only if it appears **nowhere** in the stored text: a two-column page may store words in a different order than OCR reads them, and order alone is not a loss. If the missing letters are at least 5% of the page, it is a "bad" risk; below that, a warning.

**Glued words:** one stored word whose letters match two or more separate words on the page, for example stored "Builtasurvivalmodel" against visible "Built a survival model". It must have at least 8 letters, at least two of the visible pieces must have 2+ letters, and emails and links are skipped (they are meant to be one word).

**Image-only page (a scan):** the page shows at least 60 letters but the stored text has fewer than a fifth of them:

```latex
|V| \ge 60 \quad\text{and}\quad |E| < 0.2\,|V|
```

The 60-letter floor stops a lone logo from triggering it.

### Step 5: parsing a scanned resume

Some real systems run OCR on scans and parse what it reads; most just read the empty text layer. So for an image-only page the app adds a **With OCR** column: the same simple parser run on the OCR text, with one cleanup (OCR tends to read "ana @ example.com" with spaces, so those are joined back). Like the learned parser, it is shown but kept out of the vote.

## 11. Parsing risks: the warnings and why each exists

The Overview tab lists risks worst first, each graded ok, info, warn or bad. Every one is a simple check tied to a failure seen in the experiments. (File: `ats_sim/report.py`, `diagnose`, plus the visual check's risks.)

| Risk | How it is detected | Why it matters |
| --- | --- | --- |
| Headings a simple parser will not recognize | Short all-caps lines (1 to 5 words, no digits or punctuation) not in the heading list | Their content gets filed under the previous section (section 3) |
| Field of study not found | Some parser found a degree but none found the major | Field-of-study knockouts see "missing"; usually a missing "in" (section 5) |
| Graduation date not found | No parser found a month and year in education | Graduation-window knockouts see "missing" |
| Parsers disagree on the school | Two parsers give different schools | Often a second school or a date on the same line |
| Name not found by every parser | Some parser's name is empty | The simple parser needs the name alone on the first line |
| Unmappable glyphs | Count of `(cid:N)` codes, the PDF's way of saying "a symbol I cannot turn into a letter" | Harmless, unless a list uses those bullets as its only separators |
| Every letter is read twice | At least 5 words, and at least 20% of 4+ letter words, where letters 1, 3, 5... equal letters 2, 4, 6... ("PPrriiyyaa") | A fake-bold design draws text twice; keyword search finds nothing (one JSON Resume theme did this) |
| Hidden text | Letters lost when white or tiny text is dropped | Looks like keyword stuffing to a human |
| Two-column layout | The gutter finder from section 1 | Simple parsers interleave columns |
| Ruled tables | pdfplumber finds a table | Labels merge with their content on one line |
| More than 2 pages | Page count | Parsers cope; recruiters may not read it all |
| Text an ATS cannot read | Visual check, missing text (section 10) | Visible to people, invisible to the ATS |
| Run-together words | Visual check, glued words | Keyword search misses the words inside |
| The page is an image | Visual check, image-only | The ATS may read an empty resume |

The doubled-letter test is a nice bit of string math. For a word w, `w[0::2]` takes every other letter starting from the first and `w[1::2]` every other letter starting from the second. For "PPrriiyyaa" both give "Priya", so the word is doubled. A normal word almost never passes, which is why it needs 20% of words before warning.

## 12. How we know it works: measuring, and the ten experiments

A claim like "tables hurt parsing" is only worth something if it is measured fairly. This section explains the yardsticks, then what each experiment found. (Files: `ats_sim/evaluate.py`, `experiments.py`, `scripts/`, results in `results/`.)

### The answer key

The 16 personas in `data/personas.json` are fictional people written for this project, and their true name, degree, jobs and skills are known. Each persona is **rendered** into 5 templates × 4 layouts (single column, two columns, table, text boxes) × 2 formats (PDF, Word) = 40 versions, so 16 × 40 = 640 resumes where the right answer is known exactly. Then any parser's output can be graded.

### Counting hits and misses

For each field, compare the parser's answer with the key:

- **True positive (TP):** it found the right value.
- **False positive (FP):** it gave a value that is wrong or should not be there.
- **False negative (FN):** it missed a value that exists.

A wrong value counts as both an FP (it said something wrong) and an FN (the right thing was missed). For lists like skills, each item is checked on its own.

**Precision** asks "of what it said, how much was right?" **Recall** asks "of what was there, how much did it find?"

```latex
\text{precision} = \frac{TP}{TP + FP}, \qquad \text{recall} = \frac{TP}{TP + FN}
```

A parser that says almost nothing has high precision and low recall; one that guesses wildly has the opposite. **F1** combines them with the **harmonic mean**, which stays low if either one is low:

```latex
F_1 = \frac{2 \cdot \text{precision} \cdot \text{recall}}{\text{precision} + \text{recall}}
```

Example: precision 1.0 and recall 0.2 give an ordinary average of 0.6 but F1 = 2 × 1.0 × 0.2 ÷ 1.2 = 0.33, a fairer grade for a parser that misses 80%. **Micro-F1** adds up TP, FP and FN over all 10 fields and all resumes first, then computes F1 once.

For the learned parser, the simpler **line accuracy** is also used: the share of lines given the right label.

### Fair tests

- **Held-out data.** The parser's rules were written against the *classic* template only. The other four templates were written afterwards and the rules were never changed for them; a test fails if anyone tunes the parser to them. Testing on data that shaped the method flatters it.
- **Split by person, too.** When a network trains on some personas, it is tested on the others, so it cannot just remember a person.
- **Seeds.** Training involves randomness (starting weights, order). Repeating with 3 to 5 different **seeds** shows how much a result wobbles by luck.
- **Bootstrap confidence intervals.** With only 16 people, how sure is a number like 0.64? The **bootstrap** answers by resampling: draw 16 personas *with replacement* (some twice, some not at all), recompute F1, and repeat 2,000 times. The middle 95% of those 2,000 values (from the 2.5th to the 97.5th **percentile**) is the 95% interval, written \[0.44, 0.78\]. When comparing a layout with single column, the *same* resample is used for both (a **paired** bootstrap), so the comparison is person against same person. For pooled templates, templates are resampled too (a two-level bootstrap). If an interval for a change does not include 0, the change is unlikely to be luck; "n.s." (not significant) marks one that might be.

### The ten experiments

| # | Question | What was done | Main finding |
| --- | --- | --- | --- |
| 1 | Do layouts break parsing? | 640 resumes through both parsers | Tables cut PDF F1 to 0.37 in every template; text boxes cost 25 to 44% (PDF); two columns cost 4 to 9% on held-out templates (33% only on the dev template). Layout-aware reading recovers most of it. Knockouts suffer more than keyword search. |
| 2 | Do synonyms hurt scores? | 21 swaps like FEA vs finite element analysis | Keyword −20%, TF-IDF −16%, embedding −0.3%; an alias list fixes keyword completely |
| 3 | Can keyword stuffing fool scorers? | Visible lists, white-text lists, pasted job post | Keyword and TF-IDF fooled by any list; embedding not fooled by lists but 42% by a pasted post; dropping invisible text in the parser stops the hidden attacks for every scorer |
| 4 | How stable are rankings? | Small rewordings, 240 cases per scorer | Keyword never moved; one generic bullet moved embedding ranks 12.2 places on average in a 202-resume pool |
| 5 | Can the network learn a new template from corrections? | Teach one resume at a time, 5 seeds | One corrected resume took line accuracy from 0.64 to 0.96 on the hardest template; learning from its own guesses was unreliable; no forgetting |
| 6 | Do more training formats help? | 50 generated formats, train on 0 to 40 | Gains stop around 10 formats (0.83 to 0.93 lines); the generator flatters itself on its own formats |
| 7 | Does page geometry help the network? | Text only vs geometry, synthetic and one real resume | Looked like a win on synthetic data but was worse on a real resume; joining wrapped lines helped more (0.71 to 0.83); the app uses text only |
| 8 | OCR or vision-language model for the visual check? | 24 pages, 3 readers | OCR read 0.99 of words with 0 false alarms; the AI models invented words and raised false alarms; found the word-gap bug |
| 9 | How does it do on real resumes? | 2,482 LiveCareer resumes, labeled from their HTML | Heading list 0.82, network 0.79; 10 corrected real resumes lift it to 0.86; adding 90 real resumes to training gave 0.89 |
| 10 | Real designs nobody here made? | 54 JSON Resume themes, 864 resumes | Simple parser F1 0.47, network 0.55 (= the ceiling); most designs defeat simple rules; one theme doubles every letter |

### Three lessons worth remembering

1. **Synthetic tests can lie.** In experiment 7 the geometry network looked best on synthetic resumes and was worst on a real one, because it had partly learned to recognize this project's own renderer. Always test on data from somewhere else.
2. **Fix what the model reads before giving it more to read.** Joining wrapped lines and fixing word gaps helped more than any new feature.
3. **There is no free lunch in scoring.** The scorer that best handles synonyms (embeddings) is the least stable; the most stable (exact keywords) is blind to synonyms and easy to stuff.

### How real resumes got labels without anyone reading them (experiment 9)

The LiveCareer dataset keeps each resume's HTML beside its PDF, and the HTML marks sections with codes like `SECTION_EXPR` (experience) or `SECTION_EDUC` (education). For each PDF line: reduce it to lowercase letters and digits, find that string in the HTML's letters, searching just ahead of the previous match first (both read in the same order) and then up to 3,000 letters around it (a two-column list reads in a different order), and give the line the section code that owns most of the matched letters. That labeled 97.4% of 156,701 lines automatically. Only aggregate results are published; the resumes stay out of the repository.

## 13. The app and the download

Everything above is Python code. The app wraps it in a small local website, and the download packs that website, Python and every model into one folder you can double-click.

### How the app is built

- **A local web server** (`ats_sim/webapp/server.py`, built with **FastAPI** and run by **uvicorn**). It listens only on 127.0.0.1, the address that means "this computer", so nothing on the network can reach it. The page talks to it through a handful of **API** addresses: `/api/analyze` takes your file and returns the whole analysis as JSON (a text format for data), `/api/learn` teaches the network, `/api/screen` runs the recruiter view, `/api/search` runs Boolean search, `/api/research` serves the experiment charts.
- **A web page** (`ats_sim/webapp/static/`): plain HTML, CSS and JavaScript with no outside libraries, so it works offline. It draws the results, the tabs and the charts.
- **A window** (`ats_sim/desktop.py`). On Windows and macOS, **pywebview** shows the page in its own window. On Linux it opens your browser, and the app quits itself 3 minutes after you close the tab.
- **Your data stays local.** Uploaded resumes are analyzed and deleted. The learned model and a log live in `~/.ats_sim` (Windows: `%APPDATA%\ats_sim`). The only network call is an optional version check, off unless you turn it on.

### How the download is built

You cannot ask a normal user to install Python and 50 libraries, so **PyInstaller** collects the Python interpreter, every library and every data file into a folder with one program in it (`packaging/ats_sim.spec`). Some choices that keep it working and smaller:

- **No PyTorch.** The MiniLM model runs through onnxruntime instead (section 7), same answers, far smaller.
- **Only English.** spaCy ships code for about 70 languages; all but English are left out.
- **A folder, not one packed file.** A one-file program unpacks itself (about 500 MB) into a temporary folder on every launch. As a folder, the window can open after 2 seconds instead of 9 (measured on Linux, version 1.7.1).
- **The engines folder.** OpenResume (with its own Node.js) and pyresparser (frozen with its own Python 3.8) sit in `engines/` beside the program, with their licenses in `engines/THIRD_PARTY.md`. On macOS they are inside the .app.
- **The starting model is pre-trained** during the build, so the learned parser is ready at once instead of training for 10+ minutes on your computer.

### How every release is checked

GitHub Actions, a service that runs scripts on rented machines, builds the app on four systems: Windows, macOS Apple Silicon, macOS Intel and Linux (`.github/workflows/desktop.yml`). On each one it:

1. trains the starting model once and shares it with all four builds;
2. builds the engines and the app;
3. **starts the finished app**, waits until it is ready, analyzes a fictional test resume with every feature switched on, and runs `scripts/check_full_package.py`, which fails the build if any feature is missing (semantic scorer, real-resume pool, OCR, SkillNer, learned parser, both engines, the vote);
4. zips it, and only if all four pass, publishes the release.

A separate workflow runs the test suite (about 195 tests with **pytest**) on every change. Tests force the light LSA backend so they run without downloading models.

### Where to look in the code

| Folder or file | What lives there |
| --- | --- |
| `ats_sim/parser.py` | Text extraction, reading order, heading list, field rules |
| `ats_sim/learn/` | Geometry reader, neural line tagger, labels, local model store |
| `ats_sim/jd.py`, `jd_rules.py` | Reading job posts |
| `ats_sim/knockout.py` | Screening rules |
| `ats_sim/scorers.py`, `skills.py` | The scorers and the skill list |
| `ats_sim/engines.py` | OpenResume, pyresparser, SkillNer and the vote |
| `ats_sim/visual.py` | Rendering, OCR and the comparison |
| `ats_sim/report.py` | Ties it all together for one resume, plus the risks |
| `ats_sim/render.py`, `formats.py` | Generating the synthetic test resumes |
| `ats_sim/webapp/` | The server and the web page |
| `scripts/` | Experiments, data downloads, builds |
| `data/`, `results/` | Personas, jobs, skills; experiment outputs |

## 14. Glossary

| Term | Plain meaning | Section |
| --- | --- | --- |
| Adam | A version of gradient descent that adapts each weight's step size to how noisy its gradient has been | 4 |
| API | A set of addresses a program answers on; the web page asks the server for results through it | 13 |
| ATS | Applicant tracking system: software that collects, parses, screens and ranks job applications | 0 |
| Backpropagation | Computing every weight's gradient with the chain rule, from the output back to the input | 4 |
| Bootstrap | Estimating uncertainty by resampling your data with replacement many times | 12 |
| Catastrophic forgetting | A network overwriting old knowledge when trained only on new examples | 4 |
| Character n-gram | Every run of n letters inside a word ("pyt", "yth") | 4 |
| Classification | Choosing one label out of a fixed set | 4 |
| Confidence interval (95%) | A range that would contain the true value in about 95% of repeated studies | 12 |
| Cosine similarity | How closely two vectors point the same way, from 0 (unrelated) to 1 (same) | 7 |
| Cross-entropy | The loss −log(probability given to the right answer) | 4 |
| Dot product | Multiply matching entries of two vectors and add them up | 7 |
| Embedding | A list of numbers that represents a text's meaning | 7 |
| Epoch | One pass over all the training data | 4 |
| F1 | Harmonic mean of precision and recall | 12 |
| Feature vector | A line or document turned into a list of numbers a model can use | 4 |
| Gradient descent | Training by repeatedly nudging each weight downhill on the loss | 4 |
| Gutter | The empty vertical strip between two columns | 1 |
| Hashing trick | Storing features in a fixed number of slots chosen by a hash function | 4 |
| Held-out data | Test data that played no part in building the method | 12 |
| IDF | Inverse document frequency: how rare a term is across the pool | 7 |
| In-sample | Measured on the same data that shaped the method, so optimistic | 9 |
| Knockout | A screening rule that can reject on its own (degree, GPA, graduation date, work authorization) | 6 |
| Learning rate | How big each training step is (0.002 here) | 4 |
| Log damping | Using 1 + ln(count) so repeats count for less and less | 8 |
| Median | The middle value after sorting | 2 |
| Mean pooling | Averaging many vectors into one | 7 |
| Micro-F1 | F1 computed once from counts added over all fields and documents | 12 |
| Mini-batch | A small group of examples (64 here) used for one training step | 4 |
| MLP | Multi-layer perceptron: layers of weighted sums with a bend (ReLU) between them | 4 |
| Noun phrase | A noun with its describing words ("process validation") | 6 |
| OCR | Optical character recognition: reading text from an image | 10 |
| Paired comparison | Comparing each person with themselves under two conditions | 12 |
| Parse | Turn a file into structured fields | 0 |
| Percentile | The value below which a given share of the data falls | 12 |
| Point | 1/72 of an inch, the PDF unit of length | 1 |
| Precision | Of what the parser said, the share that was right | 12 |
| Recall | Of what was there, the share the parser found | 12 |
| Regex | A text pattern, like a template for what to look for | 5 |
| ReLU | max(0, t): keeps positives, zeroes negatives | 4 |
| Render | Turn a document into a picture of its pages | 10 |
| Replay buffer | Stored earlier training examples, mixed into new training to avoid forgetting | 4 |
| Seed | The starting number for randomness, so a run can be repeated exactly | 12 |
| Softmax | Turns scores into probabilities that are positive and sum to 1 | 4 |
| Standard deviation (σ) | How spread out a set of numbers is | 1 |
| TF-IDF | Term counts weighted by rarity | 7 |
| Token | A word or word piece, the unit a model reads | 7 |
| Transformer | A neural network layer where every token looks at every other token | 7 |
| Vector | An ordered list of numbers | 7 |
| Vision-language model | An AI model that looks at an image and writes text about it | 10 |

### Where to go next

Read the code in the order of this guide: `parser.py`, then `learn/geometry.py`, `learn/tagger.py`, `scorers.py`, `report.py`. Run `pytest` and change one rule (for example add "Highlights" to the heading list) to see which tests and numbers move. The README holds every result table in full.
