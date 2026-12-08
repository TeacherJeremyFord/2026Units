# 2026 Units

Quizzes and lectures for Kwizzit Live, one folder per lesson in `kwizzits/`. Folders can be nested any way you like
(for example `kwizzits/Grade 8/Winter Festivals/Part 1/`): any folder holding a `.kzt` file is a lesson.

`kwizzits/student-page.json` lists the lessons shown on the student page (`/play`), by folder path.

## Using these lessons on a Kwizzit Live server

Start the server with `LESSONS_REPO=TeacherJeremyFord/2026Units`. At start it copies `kwizzits/` from here into its
own library and works from that copy; if GitHub can't be reached it uses the copy it already has. Results stay on the
machine that ran the game.
