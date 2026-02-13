📌 Project Title

Event Calendar with Reminder System 

🔹 Project Description

Designed and developed a Event Calendar application in C that allows users to manage personal/institutional events with reminders. The system supports event creation, deletion, search, monthly calendar display, and file-based persistence using binary storage.

🔹 Technologies Used

C Programming

Data Structures (Singly Linked List)

Dynamic Memory Allocation (DMA)

File Handling (Binary Files – fwrite(), fread())

Makefile (GNU Make)



✨ Features

➕ Add new events with unique Event ID

📆 Display monthly calendar

🔍 Search events by date

❌ Delete events

💾 Save events to binary file

🔄 Sync events from file on startup

⏰ Upcoming event reminders

📂 Persistent storage using events.dat


🔹 Technical Implementation

Implemented modular user-defined functions:

add_event()

delete_event()

display_calendar()

save_events()

load_events()

find_event()

upcoming_reminders()

Used Structure + Singly Linked List (SLL) for dynamic event management

Implemented binary file handling for persistent storage

Developed Makefile for build automation

🔹 Responsibilities

Designed event data structure

Implemented linked list logic for CRUD operations

Developed file handling for data persistence

Ensured duplicate Event ID prevention

📁 Project Structure
event_calendar/
│── main.c
│── event.c
│── event.h
│── makefile
│── readme.txt
│── events.dat (generated after execution)
