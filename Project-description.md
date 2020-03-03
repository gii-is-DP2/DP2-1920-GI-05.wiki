# Summary

The web application will consist of a web page where pet owners will be able to register their pets to tournaments created by the administrators of the website, who are responsible for publishing the information of the tournaments and the fields where they are held. Pets are assigned to guides so that their owners can request to participate in tournaments. The judge users can publish the report that each participating pet has had in each tournament, so that when it has finished a ranking with the three pets with the highest score will be published. 


## New entities involved


* Tournaments
* Applications
* Fields
* Reports
* Categories
* Rankings

### New roles

* Administrator
* Jugde
* Guide

**Pets and Owners are the old entities & roles involved in the project**


## User Story 1 
As an Administrator, I want to be able to create a tournament so that the owners users can apply for participe in new tournaments .

### A positive case
Create a tournament with valid dates and data.

### A negative case
Create a tournament with a start date past to the current date.


## User Story 2
As an Administrator, I want to be able to create categories for the tournaments so that I can introduce new dog sports to the system.

### A positive case
Create a category with a new name.

### A negative case
Create a category with a name equal to a category that already exists in the system.

## User Story 3
As an Administrator, I want to be able to list all the categories of the system so that I can manage the categories of the system.

### A positive case
The list shows all categories of the system.

### A negative case
The list does not show all categories of the system.


## User Story 4
As an Administrator, I want to be able to create fields for the tournaments so that we can have more variety to do the tournaments.

### A positive case
Create a field with valid data.

### A negative case
Create a field with a name equal to a field that already exists in the system.


## User Story 5
As an Administrator, I want to add a field to a tournament, so that contestants know what kind of obstacles or tests there will be.

### A positive case
Add a field to a torunament that does not have a field yet.

### A negative case
Add a field to a tournament that already has an added field.

## User Story 6
As an Administrator, I want to be able to list all the fields of the system so that I can manage the fields of the system.

### A positive case
The list shows all fields of the system.

### A negative case
The list does not show all fields of the system.



## User Story 7
As an Administrator, I want to be able to assign a judge to a tournament so that every tournament have a assigned judge.

### A positive case
The tournament does not have assigned a judge yet.

### A negative case
The tournament does have already assigned a judge.


## User Story 8
As an Administrator, I want to be able to list applications so that I can manage the applications for the  users that apply for participate in a specific tournament.

### A positive case
The list shows the applications sent for a specific tournament.

### A negative case
The list shows the applications sent for several tournaments.

## User Story 9
As an Administrator, I want to be able to accept or reject applications so that users who have sent a request are informed of their participation in a tournament.

### A positive case
The administrator change the status of the application from pending to accepted.

### A negative case
The administrator add a rejected reason, but the status still in pending.


## User Story 10
As an Administrator, I want to be able to use the mean score of the reports to make the ranking from a tournament so that I can make the ranking of a tournament. 

### A positive case
The ranking shows the three pets with the highest score if all the pets have been made a report

### A negative case
The ranking shows the three pets with the highest score but no report has been made yet


## User Story 11
As an Administrator, I want to be able to see a list of the all the tournaments of the system so that I can manage easily all the tournaments of the systemt. 

### A positive case
The list shows all tournaments of the system.

### A negative case
The list does not show all tournaments of the system.

## User Story 12
As an Owner, I want to be able to see a list of the active tournaments so that I can know which tournaments can I apply for.

### A positive case
The list only shows tournaments that have not finished yet.

### A negative case
The list shows all tournaments of the system.


## User Story 13
As an Owner, I want to be able to register my pet on a tournament so that my pet can participates on a tournament.

### A positive case
Register a pet with a new identifier.

### A negative case
Register a pet with a old identifier.


## User Story 14
As an Owner, I want to see a list of the applications that I have sent for my pets so that I can check the status of the applications that I have made.

### A positive case
The list only shows the applications made by the owner for the pets that the owner has registered.

### A negative case
The list shows pet requests that the owner has not registered.

## User Story 15
As an Owner, I want to assign a guide to my pet so that my pet is available to participate on a tournament. 

### A positive case
A guide is assigned to the pet that does not have a guide assigned before

### A negative case
The pet already has a guide assigned

## User Story 16
As an Owner, I want to be able to have access to the reports when the tournament has finished so that I can know my pet’s rating.

### A positive case
The list shows the reports that have been made for the tournament when the end date of this is past

### A negative case
It shows a list of reports of a tournament that has not yet finished


## User Story 17
As an Owner, I want to see a list of the reports of my pets so that so that I can see the rating that they had got in the past tournaments.

### A positive case
The list shows the reports of the pets that the owner has registered in the system

### A negative case
The list shows the reports of other pets that the owner has not registered.

## User Story 18
As a Jugde, I want to be able to create a report to a pet that participated in a tournament so that I can publish the score that a pet obtained.

### A positive case
Create a report with valid ticket and data.

### A negative case
Create a report with a negative score. 


## User Story 19
As a Jugde, I want to be able to see a table with all the tournaments where I have to write reports so that I can know in which tournaments I have to write reports.

### A positive case
The list only shows the tournaments where the logged judge have to write reports.

### A negative case
The list only shows all the tournaments of the system.

## User Story 20
As a Jugde, I want to be able to see a list with my reports  so that I can manage easily all the reports that I have made.

### A positive case
The list only shows the reports that the jugde has made.

### A negative case
The list only shows all the reports of the system.


## User Story 21
As a Guide, I want to be able to see a list with the pets that I have been assigned so that I can know the data of the pets that I train.

### A positive case
The list only shows the pets assigned to the guide.

### A negative case
The list shows pets that are not assigned to the guide.


## User Story 22
As a Guide, I want to be able to see a list with the reports of the pets that I have assigned to me so that I can know the rating of the pets that I train.

### A positive case

The list only shows reports of the pets assigned to the guide.

### A negative case
The list shows reports of pets that are not assigned to the guide.
