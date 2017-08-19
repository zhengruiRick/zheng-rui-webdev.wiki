# Project Description

This project is for a loaner system for IT department in big company.

I worked for IT department for a big company last semester, we had a lot of request from our colleague to have some equipment as loaner from our department for a temporary solution for some emergency situation, such as laptop breaks and need 2-3 days to get that fixed by manufacture, need to do a presentation but lack of dongle, need a charger for international business trip. I found we had trouble mange our loaner equipment. Here are the problems I found:
1.	Lack of stock information dynamically
2.	Need manually record the person who checked out the equipment
3.	Do not have a system to remind colleague to return the loaned equipment
4.	Cannot reserve the equipment
5.	Do not know the information of the equipment itself (such as warranty information, models of a computer)
6.	Do not know which equipment that a specific user used, in case the user need to fetch the files on the equipment (for loaner laptop or desktop)

This project is a single page application website to solve these problems, we are target at our internal users, all of which have a company email associate with office 365, we will force user to login to this account to fetch the user information. We will record everything towards the loaner, such as stock status, check in or check out, reserve the equipment by user directly and even remind the user to return the equipment. Also, for all the loaner computers, we will connect the information with Dell’s warranty information date base so that we will know the information for the computer.

Here is some important ideas that this website have:

There will be 3 different human users:
λ	Admin
λ	General user
λ	Anonymous User
Every human user expect for anonymous user will need to login as Google account (suppose it is the company’s account) or admin can create a account for users for security reasons. 

The domain objects and relationships:
λ	Equipment
λ	Task

For each human user,

(goals the user could accomplish)
λ	Admin can read, create, remove, update anything
λ	General user can read some specific list of equipment (his loaner list, marked as available) and create a task
λ	Anonymous User only read a specific list of equipment (marked as available)

(relations with other users)
λ	Admin can read, create, delete, edit user 

(relations with domain objects)
λ	Admin can read, create, delete, edit equipment and can delete a task
λ	General user can create a task

For each domain object
(relations with other domain objects)
λ	Task include equipment
λ	User include equipment 

