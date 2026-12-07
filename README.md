# Deep Learning Quiz: 24CSC604, Sahrdaya CET

An online MCQ quiz with automatic marking. It has two quizzes, one for each presentation:

| Quiz | Presentation | Questions |
| --- | --- | --- |
| Quiz 1 | Introduction to Deep Learning | 15 |
| Quiz 2 | Binary Classification & Logistic Regression | 16 |

Each student enters a name and roll number, then answers the questions. Questions and options come in a random order, and a 15-minute timer runs. When the student submits, they see their score, a grade and every correct answer with a short reason. They can also download the result as a text file.

## 1. Put it on GitHub Pages (one time, about 5 minutes)

1. Sign in to https://github.com/AnilAntony-coder.
2. Click **New** (new repository). Name it `dl-quiz`, set it to **Public**, and click **Create repository**.
3. Click **uploading an existing file**, drag in `index.html` (and this `README.md`), then click **Commit changes**.
4. Open **Settings → Pages**. Under *Build and deployment*, set **Source** to *Deploy from a branch*, set **Branch** to `main` / `(root)`, and click **Save**.
5. Wait 1–2 minutes. Your quiz is live at:
   **https://anilantony-coder.github.io/dl-quiz/**

## 2. Links to share with students

| When | Link to share |
| --- | --- |
| After Presentation 1 (Introduction to DL) | https://anilantony-coder.github.io/dl-quiz/?quiz=1 |
| After Presentation 2 (Binary Classification & LR) | https://anilantony-coder.github.io/dl-quiz/?quiz=2 |
| Both quizzes (student chooses) | https://anilantony-coder.github.io/dl-quiz/ |

The `?quiz=1` or `?quiz=2` at the end opens that quiz directly.

## 3. Collect all scores in a Google Sheet (optional)

Without this step, each student shows their result screen or the downloaded file. With it, every submission is saved as a row in your sheet.

1. Create a Google Sheet and add a first row: `Time | Name | Roll | Quiz | Score | Total | Percent | Time used`.
2. Open **Extensions → Apps Script**, delete the sample code, and paste:

```javascript
function doPost(e) {
  const d = JSON.parse(e.postData.contents);
  SpreadsheetApp.getActiveSpreadsheet().getSheets()[0]
    .appendRow([new Date(), d.name, d.roll, d.quiz, d.score, d.total, d.percent, d.time]);
  return ContentService.createTextOutput("ok");
}
```

3. Click **Deploy → New deployment → Web app**. Set *Execute as* to **Me** and *Who has access* to **Anyone**, then click **Deploy** and allow access.
4. Copy the **Web app URL**. In `index.html`, find this line:
   `const SHEET_URL = "";` and paste the URL between the quotes.
5. Upload the changed `index.html` to GitHub again (it replaces the old file).

## 4. Change the quiz later

All settings and questions are at the top of the `<script>` part of `index.html`:

- `TIME_LIMIT_MIN = 15` sets the minutes per quiz.
- In each question, `q` is the question, `o` is the four options, `a` is the number of the correct option (0 = first), and `e` is the explanation shown after submitting.
- To add a quiz for the next lecture, copy the `"2": { ... }` block, rename it `"3"`, and change the questions. It then opens with `?quiz=3`.

**Note:** this is a simple website with no server. A student who knows HTML can open the page source and see the answers. Use it for practice and class tests, not for a final exam.
