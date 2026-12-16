Deep Learning Quiz: 24CSC604, Sahrdaya CET
An online MCQ quiz with automatic marking. It has seven quizzes: one for each presentation, one for the Python lab, and three for the Module I lecture slides (one per part):
Quiz
Presentation
Questions
Quiz 1
Introduction to Deep Learning
15
Quiz 2
Binary Classification & Logistic Regression
16
Quiz 3
Gradient Descent, Derivatives & Computation Graph
16
Quiz 4
Python Lab: Binary Classification & Logistic Regression (code)
16
Quiz 5
Module I Part 1: Perceptrons & MLPs
15
Quiz 6
Module I Part 2: Activation, Risk & Loss
15
Quiz 7
Module I Part 3: Backpropagation & Training Issues
15
Each student enters a name and roll number, then answers the questions. Questions and options come in a random order, and a 15-minute timer runs. When the student submits, they see their score, a grade and every correct answer with a short reason. They can also download the result as a text file.
1. Put it on GitHub Pages (one time, about 5 minutes)
Sign in to https://github.com/AnilAntony-coder.
Click New (new repository). Name it dl-quiz, set it to Public, and click Create repository.
Click uploading an existing file, drag in index.html (and this README.md), then click Commit changes.
Open Settings → Pages. Under Build and deployment, set Source to Deploy from a branch, set Branch to main / (root), and click Save.
Wait 1–2 minutes. Your quiz is live at: https://anilantony-coder.github.io/dl-quiz/
2. Links to share with students
When
Link to share
After Presentation 1 (Introduction to DL)
https://anilantony-coder.github.io/dl-quiz/?quiz=1
After Presentation 2 (Binary Classification & LR)
https://anilantony-coder.github.io/dl-quiz/?quiz=2
After Presentation 3 (Gradient Descent)
https://anilantony-coder.github.io/dl-quiz/?quiz=3
After the Python Lab (Binary Classification & LR code)
https://anilantony-coder.github.io/dl-quiz/?quiz=4
After Module I Part 1 (Perceptrons & MLPs)
https://anilantony-coder.github.io/dl-quiz/?quiz=5
After Module I Part 2 (Activation, Risk & Loss)
https://anilantony-coder.github.io/dl-quiz/?quiz=6
After Module I Part 3 (Backpropagation & Training Issues)
https://anilantony-coder.github.io/dl-quiz/?quiz=7
All quizzes (student chooses)
https://anilantony-coder.github.io/dl-quiz/
The ?quiz=1 or ?quiz=2 at the end opens that quiz directly.
3. Collect all scores in a Google Sheet (optional)
Without this step, each student shows their result screen or the downloaded file. With it, every submission is saved as a row in your sheet.
Create a Google Sheet and add a first row: Time | Name | Roll | Quiz | Score | Total | Percent | Time used.
Open Extensions → Apps Script, delete the sample code, and paste:
function doPost(e) {
  const d = JSON.parse(e.postData.contents);
  SpreadsheetApp.getActiveSpreadsheet().getSheets()[0]
    .appendRow([new Date(), d.name, d.roll, d.quiz, d.score, d.total, d.percent, d.time]);
  return ContentService.createTextOutput("ok");
}
Click Deploy → New deployment → Web app. Set Execute as to Me and Who has access to Anyone, then click Deploy and allow access.
Copy the Web app URL. In index.html, find this line: const SHEET_URL = ""; and paste the URL between the quotes.
Upload the changed index.html to GitHub again (it replaces the old file).
4. Change the quiz later
All settings and questions are at the top of the <script> part of index.html:
TIME_LIMIT_MIN = 15 sets the minutes per quiz.
In each question, q is the question, o is the four options, a is the number of the correct option (0 = first), and e is the explanation shown after submitting.
To add a quiz for the next lecture, copy the "4": { ... } block, rename it "5", and change the questions. It then opens with ?quiz=5.
Note: this is a simple website with no server. A student who knows HTML can open the page source and see the answers. Use it for practice and class tests, not for a final exam.
