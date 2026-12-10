Networking Fundamentals Quiz
A single-file, no-build quiz (`index.html`) with 15 questions: single-choice, choose-N, and matching.
Students enter their name, answer each question, then see a per-question review explaining why each answer was right or wrong. Results are emailed to the instructor.
Deploy on GitHub Pages
Create a new GitHub repo and add `index.html` and this `README.md`.
In the repo go to Settings > Pages, set Source to Deploy from a branch, choose `main` and `/ (root)`, and save.
Your quiz will be live at `https://<your-username>.github.io/<repo-name>/` in a minute or two.
Turn on the email feature (Web3Forms, free)
GitHub Pages is static, so it cannot send email itself. This quiz uses Web3Forms:
Go to https://web3forms.com, enter `chuck.zavos@gwmek.org`, and request an access key. The key is emailed to that address.
Open `index.html` and replace `YOUR_ACCESS_KEY_HERE` in the `CONFIG` block near the top of the script with your key.
Commit and push. Each completed quiz will email you the student's name, score, and every question with their answer and the correct answer.
(Recommended) In the Web3Forms dashboard, restrict the key to your GitHub Pages domain.
The access key is meant to be public. If the key is missing or the send fails, the results page offers a pre-filled `mailto:` link as a fallback.
Edit the questions
All questions live in the `QUESTIONS` array in `index.html`. Each has `type` (`single`, `multi`, or `match`), `answer`, a `why` explanation, and per-option `notes` that explain why a wrong choice is wrong.
Note
Because this is a client-side page, the answers are visible to anyone who views the page source. That is fine for practice or low-stakes use; for graded exams you would need a server-side checker.
