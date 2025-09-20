# Penn Labs Backend Challenge

## Documentation

Username is created with a username field and a id field. I decided to generate the userid using uuid, which guarantees 
a unique id. Hence, I also declare the id field unique, this id will be used to track user profile when username change api route is created.
However, the primary key will still be username, as this will make it easier to test for smaller example like this one. For example, when inputting the JSON data for api calls
I can write the name rather than trying to obtain the long user id. 

The User model will also contain 1 relation with Comment and 2 with clubs. These are for the purpose of author, favourite, and member respectively.

I made Club code the primary key for Club, but I also kept name unique. As it doesn't make sense for two clubs/users to have the same name. Hence, for the same reason with users,
most api calls for club used their name rather than code. There is one exception to this rule, which is the modify route. Since the name itself can change, I found it less confusing
to use club code for that one instead. 

For the comments, I decided to follow a treenode structure to easily express the comment chains. More justification for the design can be seen in answer to writeup question2. 

I also made extra api calls:
-   I made the favourite a club twice unfavouriting it, because that is normally what is done in youtube videos, etc. :)
- I created a join and exit option for clubs, because it just doesn't make sense to not have the option to join clubs.
- I made a helper for all one club to one user api calls as I realize they all havea repeated session of checking whether we are given club/user or not. 
- I made all return type JSON so they are be readily used for next api calls, etc. 

GET /api/clubs: return every club name 

GET /api/clubsdetail: return each fields of everyclub

GET /api/users/<string:username>: return the field of the user with given username

GET /api/clubs/<string:clubname>: search for the clubs with given string as its name's substring

GET /api/tags: show all tags and the number of clubs associated with each tag

GET /api/clubs/<string:name>/comment: getting all comments and their time for the given club

POST /api/clubs: create a club 
- string name 
- string code 
- string description 
- string list tags

POST /api/clubs/<string:name>/favourite: allow the username in data to favourite the club
- string username

POST /api/clubs/<string:name>/join: allow the username in data to join the club
- string username

POST /api/clubs/<string:name>/quit: allow the username in data to quit the club
- string username

POST /api/clubs/<string:name>/quit: allow the username in data to add the comment provided in data to the given club
- string username 
- string body 
- string parent, nullable

PATCH /api/clubs/<string:code>/modify: modify the inputted club's fields except code 
- string name
- string description 
- string list tags




## Installation

1. Click the green "use this template" button to make your own copy of this repository, and clone it. Make sure to create a **private repository**.
2. Change directory into the cloned repository.
3. Install `pipx`
   - `brew install pipx` (macOS)
   - See instructions here https://github.com/pypa/pipx for other operating systems
4. Install `poetry`
   - `pipx install poetry`
5. Install packages using `poetry install`.

## File Structure

- `app.py`: Main file. Has configuration and setup at the top. Add your [URL routes](https://flask.palletsprojects.com/en/1.1.x/quickstart/#routing) to this file!
- `models.py`: Model definitions for SQLAlchemy database models. Check out documentation on [declaring models](https://flask-sqlalchemy.palletsprojects.com/en/2.x/models/) as well as the [SQLAlchemy quickstart](https://flask-sqlalchemy.palletsprojects.com/en/2.x/quickstart/#quickstart) for guidance
- `bootstrap.py`: Code for creating and populating your local database. You will be adding code in this file to load the provided `clubs.json` file into a database.

## Developing

0. Determine how to model the data contained within `clubs.json` and then complete `bootstrap.py`
1. Activate the Poetry shell with `poetry shell`.
2. Run `python3 bootstrap.py` to create the database and populate it.
3. Use `flask run` to run the project.
4. Follow the instructions [here](https://www.notion.so/pennlabs/Backend-Challenge-862656cb8b7048db95aaa4e2935b77e5).
5. Document your work in this `README.md` file.

## Submitting

Follow the instructions on the Technical Challenge page for submission.

## Installing Additional Packages

Use any tools you think are relevant to the challenge! To install additional packages
run `poetry add <package_name>` within the directory. Make sure to document your additions.
