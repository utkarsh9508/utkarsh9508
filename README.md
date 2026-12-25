# Hi, I'm Utkarsh Raj

Third-year B.Tech CSE student at VIT Vellore (class of 2028), looking for software development (SDE) opportunities. I build web apps, database systems and computer vision projects.

[Portfolio](https://utkarshraj.app) · [Resume](https://utkarshraj.app/Utkarsh_Raj_Resume.pdf) · [LinkedIn](https://www.linkedin.com/in/utkarshsingh9508) · [Email](mailto:utkarshsingh9449@gmail.com)

## Projects

### [Library Management System](https://github.com/utkarsh9508/LibraryManagementSystem)
`Flask` `MySQL` `SQLite` · Solo project

A library app where the database enforces the lending rules itself.

- **Problem:** two librarians can issue the same copy at the same moment.
- **Approach:** a stored procedure checks every rule in one transaction, locking the member and the free copies with `SELECT ... FOR UPDATE`.
- **Also:** triggers handle fines and the audit log, and the app's MySQL user can't write loans directly.

### [SheetGuard](https://github.com/harshvgolhani/Compiler-Design-Project)
`Python` `JavaScript` `Google Apps Script` · Team of 3

A Google Sheets add-on that checks spreadsheet formulas the way a compiler checks code.

- **Problem:** wrong ranges, mixed units and circular references change totals without anyone noticing.
- **Approach:** formulas go through a lexer, parser and type checker. A dependency graph finds cycles with Tarjan's algorithm and orders recalculation with a topological sort.
- **Testing:** 131 automated tests, including checks that five execution engines give the same results.

### [Human Activity Recognition](https://github.com/utkarsh9508/human-activity-recognition)
`PyTorch` `MediaPipe` `OpenCV` · Team of 2

A webcam pipeline for training and running activity recognition models on body movement.

- **Problem:** one pose can belong to several actions, so the model has to learn movement over time.
- **Approach:** a graph neural network (ST-GCN) over body joints, with a CNN-LSTM baseline to compare against.
- **Evaluation:** supports testing on people the model never trained on. Accuracy results aren't published yet.

### [Thermal Person Detection](https://github.com/utkarsh9508/thermal-person-detection)
`Python` `OpenCV` `Raspberry Pi`

Finds people and estimates their distance from a 32×24 heat sensor, so it doesn't need light. Results go to another device over UART.

## Skills

**Languages:** Python, C++, Java, C, JavaScript, SQL  
**Web and databases:** React, Tailwind CSS, Flask, MySQL, SQLite  
**Computer vision:** PyTorch, MediaPipe, OpenCV  
**Fundamentals:** data structures and algorithms, DBMS, operating systems, computer networks, OOP

Currently practising DSA and learning cloud computing.

## Beyond code

- 5th place, HackBattle (IEEE-CS, graVITas'26)
- Board Member / Co-Secretary, The WhiteHats Club: helping run CTFs, hackathons and coding sessions
