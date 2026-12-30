<a id="top"></a>
![Library Management System](docs/banner.svg)

**Author:** Crystelle Villanueva | **License:** [MIT](LICENSE)

[Purpose](#purpose) | [Features](#features) | [Roles](#roles) | [Interfaces](#interfaces) | [How to run](#run) | [Files](#files) | [Troubleshooting](#help) | [IT support](#it) | [Credits](#credits)

<a id="purpose"></a>
![Purpose, problem and solution](docs/h-purpose.svg)

### Purpose
To give a school or small library one desktop system for its catalog, members, circulation, fines and reports, with access limited by role.

### Problem
- Paper logs and spreadsheets make it slow to check whether a book is available.
- Due dates and fines are easy to miss or miscalculate.
- Anyone with the file can change anything, and nothing records who did it.

### Solution
- A searchable catalog whose available copies update on issue and return.
- Overdue fines calculated on return, with payments recorded.
- Four access levels, approval for new accounts, and an audit log.

![System architecture](docs/architecture.svg)

[Back to top](#top)

<a id="features"></a>
## Features
| Module | What it does |
|---|---|
| Authentication | Landing page, login, sign-up with approval, salted SHA-256 passwords, 10-minute idle logout |
| Books | ISBN, author, category, publisher, copies, condition, archive and restore |
| Circulation | Issue, return, renew, loan limit, due dates |
| Reservations | Request, approve, reject, cancel, pickup notice inside the app |
| Fines | Create, pay, adjust, waive |
| Reports | Totals, top books, top members, overdue, monthly loans, collections, CSV export |
| Maintenance | Settings, SQL backup, audit log |

<a id="roles"></a>
## Roles
| Level | Role | Access |
|---|---|---|
| 4 | Administrator / IT | Everything, including users, account approval, settings, backup, audit |
| 3 | Librarian | Catalog, members, circulation, reservation approval, fine control, reports |
| 2 | Library Assistant | View catalog, register members, issue and return, record reservations, take payments |
| 1 | Member / Student | Search, reserve, own loans, requests, fines, contact details and password |

[Back to top](#top)

<a id="interfaces"></a>
![Interfaces](docs/h-screens.svg)

> These are illustrations drawn from the program's layout and sample database, not captures of the running app. Fonts and spacing differ on Windows.

### Entry
![Landing page](docs/landing.svg)

<details><summary><b>Login</b></summary>

![Login](docs/login.svg)

</details>

<details><summary><b>Create account</b></summary>

![Create account](docs/signup.svg)

</details>


### Library operations
![Catalog](docs/catalog.svg)

<details><summary><b>Members</b></summary>

![Members](docs/members.svg)

</details>

<details><summary><b>Borrowing</b></summary>

![Borrowing](docs/borrowing.svg)

</details>

<details><summary><b>Reservations</b></summary>

![Reservations](docs/reservations.svg)

</details>

<details><summary><b>Fines</b></summary>

![Fines](docs/fines.svg)

</details>

<details><summary><b>Categories</b></summary>

![Categories](docs/categories.svg)

</details>

<details><summary><b>Authors</b></summary>

![Authors](docs/authors.svg)

</details>

<details><summary><b>Publishers</b></summary>

![Publishers](docs/publishers.svg)

</details>


### Administration
<details><summary><b>Users and approvals</b></summary>

![Users and approvals](docs/users.svg)

</details>

<details><summary><b>Settings and backup</b></summary>

![Settings and backup](docs/settings.svg)

</details>

<details><summary><b>Audit log</b></summary>

![Audit log](docs/audit.svg)

</details>


### Reports
<details><summary><b>Totals</b></summary>

![Totals](docs/report-totals.svg)

</details>

<details><summary><b>Top Books</b></summary>

![Top Books](docs/report-top-books.svg)

</details>

<details><summary><b>Top Members</b></summary>

![Top Members](docs/report-top-members.svg)

</details>

<details><summary><b>Overdue</b></summary>

![Overdue](docs/report-overdue.svg)

</details>

<details><summary><b>Monthly</b></summary>

![Monthly](docs/report-monthly.svg)

</details>

<details><summary><b>Collections</b></summary>

![Collections](docs/report-collections.svg)

</details>


### Member screens
<details><summary><b>My Loans</b></summary>

![My Loans](docs/my-loans.svg)

</details>

<details><summary><b>My Requests</b></summary>

![My Requests](docs/my-requests.svg)

</details>

<details><summary><b>My Fines</b></summary>

![My Fines](docs/my-fines.svg)

</details>

<details><summary><b>My Profile</b></summary>

![My Profile](docs/my-profile.svg)

</details>



[Back to top](#top)

<a id="run"></a>
![How to run](docs/h-run.svg)

**Requirements:** Windows 64-bit, [XAMPP](https://www.apachefriends.org), [MSYS2](https://www.msys2.org) installed in `C:\msys64`.

1. Extract the ZIP into a new folder.
2. Open **MSYS2 UCRT64** and install the tools once:
   ```
   pacman -S mingw-w64-ucrt-x86_64-gcc mingw-w64-ucrt-x86_64-libmariadbclient
   ```
3. Start **Apache** and **MySQL** in XAMPP.
4. Open [phpMyAdmin](http://localhost/phpmyadmin), choose **Import**, select `lms_db.sql`, click **Go**. Importing again resets `lms_db`.
5. Double-click `START.bat`. It builds `lms.exe` and opens it.

| Demo role | Username | Password |
|---|---|---|
| Admin | `admin` | `admin123` |
| Librarian | `librarian` | `lib123` |
| Assistant | `assistant` | `assist123` |
| Member | `member` | `member123` |

Change these passwords before any real use. If MySQL root has a password, set the `LMS_DB_PASS` environment variable.

**Approving an account:** sign in as admin, open **Users**, select the PENDING row, check the requested role (use **Edit** to change it), then **Approve**.

**Forms use record IDs:** read the ID in the first column of the Authors, Categories, Publishers, Books or Members list.

[Back to top](#top)

<a id="files"></a>
## Files
| File | Contents |
|---|---|
| [main.c](main.c) | Windows, landing page, login, sign-up, theme |
| [db.c](db.c) | Connection, schema, query helpers, transactions |
| [modules.c](modules.c) | Screens, buttons, SQL and role levels |
| [reports.c](reports.c) | Reports, CSV export, backup |
| [lms.h](lms.h) | Shared types and declarations |
| [lms_db.sql](lms_db.sql) | Schema and sample data (1,000 rows per table; 3 settings) |
| [START.bat](START.bat) | Build and launch |
| [docs](docs) | Interface and banner images |
| [LICENSE](LICENSE) | MIT license |

[Back to top](#top)

<a id="help"></a>
![Troubleshooting](docs/h-help.svg)

| Symptom | Cause | Fix |
|---|---|---|
| `pkg-config: command not found` | An old build script was run in Git Bash | Use `START.bat` |
| `mysql.h: No such file or directory` | Database library missing | Run the `pacman` command in step 2 |
| `gcc is not recognized` | MSYS2 missing or elsewhere | Install to `C:\msys64`, or edit the paths in `START.bat` |
| `SSL is required, but the server does not support it` | Old copy of `db.c` | Use the files in this ZIP and rebuild |
| `cannot open output file lms.exe` | App is still running | Close it, then run `START.bat` |
| `libmariadb.dll was not found` | `lms.exe` opened directly | Launch through `START.bat` |
| `Can't connect to server` | MySQL stopped or not on port 3306 | Start MySQL in XAMPP and check the port |
| `Access denied for user root` | Root has a password | Set `LMS_DB_PASS` |
| `Unknown column` | Outdated tables | Import `lms_db.sql` again (resets data) |
| Nothing changed warning | Wrong ID, no copies, loan limit or status | Check the selected record |

[Back to top](#top)

<a id="it"></a>
![IT support growth](docs/h-it.svg)

This project lets Crystelle Villanueva practice everyday IT support work:

| IT support skill | Where it appears |
|---|---|
| Account management | Approving, deactivating and resetting user accounts |
| Access control | Matching each role to only what it needs |
| Troubleshooting | Reading build, library and connection errors, then fixing the cause |
| Database care | Importing, backing up and restoring MySQL data |
| Documentation | Writing setup steps and a symptom-to-fix table |
| User support | Explaining the system to librarians and members |

**Next steps:** drop-down pickers in forms, a slower password hash, a least-privilege database account, and an installer.

<a id="credits"></a>
## Credits
Created by and credited to **Crystelle Villanueva**. Released under the [MIT License](LICENSE).

[Back to top](#top)
