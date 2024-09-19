# Connect Four
## Team
- Davis Schenkenberger

***

## Objectives
This project sets out to create an easy to use, beautiful, connect four game that uses the terminal to allow two players to compete against each other.

***

## Scope
### Inclusions
#### Game
- Client & Server
- Beautiful, easy to use text interface
- Multiplayer, with server support for multiple on-going matches
- Simple match making

#### Code Quality
- Object Oriented
- Readable, PEP8 compatible code
- Efficient
- Unit tested
- Graceful error handling
- Following best practices for python development

### Exclusions
- No user accounts
- No tracking of game play statistics
- No focus on security

### Deliverables
- Well written wiki & `README.md` to serve as documentation and instructions for use
- Repository with code that works
-

***

## Timeline
### Key Milestones
1. Sprint 0: Form teams, Setup Tools, Submit SOW 
1. Sprint 1: Socket Programming, TCP Client Server (Sept 22-Oct 06)
1. Sprint 2:  Develop Game Message Protocol, Manage Client connections (Oct 06-Oct 20)
1. Sprint 3:  Multi-player functionality, Synchronize state across clients. (Oct 20-Nov 03)
1. Sprint 4:  Game play, Game State (Nov 03-Nov 17)
1. Sprint 5: Implement Error Handling and Testing (Nov 17-Dec 6)

### Task Breakdown
- Create TCP client server - 1hr
- Create Game Protocol - 3hr
- Create Game GUI - 4hr
- Implement Game play - 4hr
- Implement tests - 2 hr
- Implement server - 2hr
- Implement game sessions - 3hr
- Implement unit tests - 2hr
- Setup tooling / CI - 1hr

***

## Technical Requirements
### Hardware
- This program is designed to be ran on a Linux machine, though it may be cross compatible
- A connection between the client and server is required
- The computer running the program must have a modern terminal installed

### Software
Python 3.12.x

#### Libraries
- Sockets
  Networking package from the standard library
- Unittest
  Unit testing package from the standard library
- [Textual](https://github.com/textualize/textual/)
  Python library designed for building nice TUI's

#### Tooling
- [UV](https://docs.astral.sh/uv/)
  An awesome python project and dependency manager
- [Ruff](https://docs.astral.sh/ruff/)
  A fast tool for python formatting and checking
- Github Actions
  Automatically run tests to check code before committing to main
- [pre-commit](https://pre-commit.com/)
  Automatically fix code formatting before commiting

### Assumptions
- The user has a computer capable of running the client
- The server is hosted somewhere the client can connect

***

## Roles and Responsibilities
Because I am working by myself I will be the project manager, developer, and tester.

## Communication Plan
I will use Github Projects to keep track of tasks and to ensure I am staying on task.

***

## Additional Notes
