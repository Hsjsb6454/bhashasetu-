Bhasha Setu

A web app to learn the languages spoken in Indian states. Users can study lessons, take quizzes, track their progress and translate words. An admin can see every user's progress and delete users.

Built with plain Java (no framework), HTML, CSS, JavaScript and MySQL.

Features
Learn: 11 languages, each with 7 everyday phrases, the script name and how to say it.
Quiz: four types (state language, phrase meaning, say it, mixed) and a practice mode per language.
My Progress: every score is saved, with overall % correct and quiz history.
Translator: English and 9 Indian languages, in both directions.
Admin panel: user list with quizzes taken, average score and last quiz, all quiz records, and delete user.
Java concepts used
Concept	Where
Inheritance and polymorphism	Person, Learner, AdminUser
Interfaces	Translatable, generic Dao<T, K>
Exception handling	TranslationException, SecurityException, SQLException mapped to HTTP codes
Collections and generics	Map<String, Map<String, String>> dictionary, List, TreeSet, ConcurrentHashMap
Multithreading and synchronization	thread pool of 8, synchronized ProgressTracker, ReentrantLock in ScoreDao
JDBC	Db, UserDao, ScoreDao, StateDao
Requirements
Java 17 or newer (JDK)
MySQL 8 and MySQL Workbench (optional)
MySQL Connector/J jar (for example mysql-connector-j-8.4.0.jar), downloaded from https://repo1.maven.org/maven2/com/mysql/mysql-connector-j/8.4.0/
Project structure
bhashasetu/
├── README.md
├── schema.sql          database, tables and state data
├── LanguageApp.java    server, models, DAO classes, API routes
├── UnitTests.java      unit tests (no database needed)
├── index.html          pages and JavaScript
├── style.css           styles
└── .gitignore
Setup
Start MySQL and run schema.sql (Workbench, or mysql -u root -p < schema.sql).
Put the Connector/J jar in the project folder.
In LanguageApp.java, class Db, set PASS to your MySQL password (and USER / URL if different).
How to run

Windows (use : instead of ; on Linux or Mac):

javac -cp ".;mysql-connector-j-8.4.0.jar" LanguageApp.java
java  -cp ".;mysql-connector-j-8.4.0.jar" LanguageApp

Open http://localhost:8080, create an account and log in.

Make an admin

After creating your account, run this in MySQL, then log out and log in again:

sql
USE langlearn;
UPDATE users SET role='admin' WHERE username='your_username';
Run the tests

The tests do not need MySQL.

javac -encoding UTF-8 LanguageApp.java UnitTests.java
java UnitTests

Expected last line: 23 passed, 0 failed.

API routes
Route	Who	What
/api/register, /api/login	everyone	create account, log in (returns a token)
/api/states, /api/quiz, /api/translate	logged in	lessons data, quiz questions, translator
/api/score, /api/progress	logged in	save a score, read own history
/api/admin/users, /api/admin/records, /api/admin/delete	admin only	track users, read records, delete a user
