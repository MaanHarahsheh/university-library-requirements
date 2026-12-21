# Requirements Engineering for a University Library

Two specifications and seven workflow images describe a university library system, from searching for a book to recording its return and notifying borrowers about due dates.

![Original library search-and-reservation sequence diagram from the requirements collection](Search%20and%20Reserve%20Book.png)

Seven workflow and class diagrams are available here. The [requirements specification](library-requirements-specification.pdf) contains the project requirements and validation tables.

## Requirements and deliverables

The specifications cover the borrower’s path from search through reservation, borrowing and return. They also describe library staff responsibilities for inventory and the expected notification workflow. These are specified behaviors of a proposed system.

- First specification (11 pages)
- Second specification (21 pages)
- [Search and reserve a book](Search%20and%20Reserve%20Book.png)
- [Borrowing process](Borrowing%20Process.png)
- [Borrowing and return model](Borrowing%20and%20Return.drawio.png)
- [Inventory administration model](Library%20Administration%20and%20Inventory.drawio%20%281%29.png)
- [Due-date notifications](Automated%20Due%20Date%20Notification.png)
- [Search and reservation model](S%26R.drawio%20.png)

### Library use cases

![Search and reservation use cases](S%26R.drawio%20.png)

![Borrowing and return use cases](Borrowing%20and%20Return.drawio.png)

![Administration and inventory use cases](Library%20Administration%20and%20Inventory.drawio%20%281%29.png)

### Borrowing and due-date notification sequences

![Borrowing sequence](Borrowing%20Process.png)

![Automated due-date notification sequence](Automated%20Due%20Date%20Notification.png)

## Trace a requirement

Open the workflow PNGs in an image viewer. Follow a borrowing scenario and identify the step that changes availability or prompts a notification. Diagrams with embedded model data can also be opened in diagrams.net.

## Verification and scope

The collection documents requirements and workflows; it contains no library application to run.


## Problem, actors and scope

Students need to find and reserve available books and follow their borrowing status. Library staff need to manage holdings, returns and inventory. The reports also specify due-date notifications, study-room access and payment-related requirements. The search-and-reservation sequence follows a request from the student through the search controller to the catalogue and database.


## Quality requirements

The specifications call for multilingual access and protection of payment data. The refined availability target is 99.9% uptime during midterm and final exam weeks. These are specified targets; no deployed system or measured service level is part of this collection.


## Seventh diagram

[Class model of users, library roles and related records](image.png) is the seventh PNG. Its generic filename hides a UML class model. It complements the six workflow images listed above and can be inspected as an image. 

![Library domain classes](image.png)

## Contributors

Maa'n Harahsheh and Laith Bitar developed this project together and shared responsibility throughout both phases.
