# EvalPro 
Building this evaluation system involves creating a digital workflow where students, faculty, and administrators collaborate to measure teaching performance. The code you provided sets up the "front end" (what people see) and the "back end" logic (how the math and data are handled) using Firebase as the database.

Multi-Role Access

Students: Can only see and rate the teachers specifically assigned to their program (e.g., a Nursing student only sees Nursing instructors).

Program Heads: Oversee a specific department, monitoring how many evaluations are finished.

Deans: See the evaluation score for the entire college.

Admins: set deadlines, add new teachers, and export final reports.

Evaluation Score

  Student Input (50%): Focuses on classroom experience (clarity, engagement).

  Program Head Input (30%): Focuses on academic quality (curriculum, mentoring).

  Dean Input (20%): Focuses on professional behavior (attendance, compliance).

CHED Scale: 
  The code automatically translates numbers into labels. If a teacher gets a 4.6, the system tags them as "Outstanding"; if   they get a 2.8, it flags them as "Needs Improvement."

Key Features in the Code
Anonymous Evaluation
  To ensure students feel safe giving honest feedback, the code uses a "Hash" system.
  It takes the Student ID and the current Semester and turns them into a long string of random letters and numbers (a         fingerprint).
  
  The system records that "Fingerprint A" evaluated "Teacher B," but it never saves the student's name or ID next to the      rating. This prevents retaliation while stopping a student from rating the same teacher twice.

Evaluation Deadline
  The system has a built-in timer.

  Admins set an "Open" and "Close" date.

  If a student tries to log in after the deadline, the code displays a Locked Overlay (a digital "Closed" sign) and         prevents any more entries.

Teacher Average Flagging System
  The Dean and Program Head dashboards have a "Flagged" tab. The code scans all scores in real-time. If any teacher's     average drops below a certain threshold (like 3.5 or 3.0), they automatically appear on this list so the leadership knows who might need extra support or training.

Automatic Reminders
  The system can connect to a service called EmailJS. With one click, an Admin can blast an email to everyone who hasn't finished their evaluations yet, reminding them of the upcoming deadline.

