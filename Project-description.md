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

# User stories


<table>
  <tr>    <th colspan="2"> User Story 1 </th>  </tr>
  <tr>    <td colspan="2" rowspan="3">As an Administrator, I want to be able to create a tournament so the owners can apply participate in new tournaments.</td>  </tr>
  <tr>  </tr>  <tr>   </tr>
  <tr>    <td ><strong>A positive test case</strong></td>     
          <td>Create a tournament with valid start date, end date and a new name.</td>  </tr>
  <tr>    <td><strong>A negative test case</strong></td>    
          <td>Create a tournament with a start date after the current date.</td>  </tr>
</table>


<table>
  <tr>    <th colspan="2"> User Story 2 </th>  </tr>
  <tr>    <td colspan="2" rowspan="3">As an Administrator, I want to be able to create categories for the tournaments so that I can introduce new dog sports to the system.</td>  </tr>
  <tr>  </tr>  <tr>   </tr>
  <tr>    <td ><strong>A positive test case</strong></td>        
          <td>Create a category with a new name.</td>  </tr>
  <tr>    <td><strong>A negative test case</strong></td>    
          <td>Create a category with a name equal to a category that already exists in the system.</td>  </tr>
</table>


<table>
  <tr>    <th colspan="2"> User Story 3 </th>  </tr>
  <tr>    <td colspan="2" rowspan="3">As an Administrator, I want to be able to list all the categories of the system so I can manage the categories of the system.</td>  </tr>
  <tr>  </tr>  <tr>   </tr>
  <tr>   <td ><strong>A positive test case</strong></td>     
         <td>The list shows all categories of the system.</td>  </tr>
  <tr>   <td><strong>A negative test case</strong></td>    
         <td>The list does not show all categories of the system.</td>  </tr>
</table>


<table>
  <tr>    <th colspan="2"> User Story 4 </th>  </tr>
  <tr>    <td colspan="2" rowspan="3">As an Administrator, I want to be able to create fields for the tournaments so that we can have more variety in the tournaments.</td>  </tr>
  <tr>  </tr>  <tr>   </tr>
  <tr>    <td ><strong>A positive test case</strong></td>     
          <td>Create a field with valid mapURL and a new name.</td>  </tr>
  <tr>    <td><strong>A negative test case</strong></td>    
          <td>Create a field with a mapURL that is not a URL.</td>  </tr>
</table>


<table>
  <tr>    <th colspan="2"> User Story 5 </th>  </tr>
  <tr>    <td colspan="2" rowspan="3">As an Administrator, I want to add a field to a tournament, so that participants know what kind of obstacles or tests there will be.</td>  </tr>
  <tr>  </tr>  <tr>   </tr>
  <tr>    <td ><strong>A positive test case</strong></td>    
          <td>Add a field to a torunament that does not have a field yet.</td>  </tr>
  <tr>    <td><strong>A negative test case</strong></td>        
          <td>Add a field to a tournament that already has an added field.</td>  </tr>
</table>


<table>
  <tr>    <th colspan="2"> User Story 5 </th>  </tr>
  <tr>    <td colspan="2" rowspan="3">As an Administrator, I want to add a field to a tournament, so that participants know what kind of obstacles or tests there will be.</td>  </tr>
  <tr>  </tr>  <tr>   </tr>
  <tr>    <td ><strong>A positive test case</strong></td>    
          <td>Add a field to a torunament that does not have a field yet.</td>  </tr>
  <tr>    <td><strong>A negative test case</strong></td>        
          <td>Add a field to a tournament that already has an added field.</td>  </tr>
</table>


<table>
  <tr>    <th colspan="2"> User Story 6 </th>  </tr>
  <tr>    <td colspan="2" rowspan="3">As an Administrator, I want to be able to list all the fields of the system so I can manage the fields of the system.</td>  </tr>
  <tr>  </tr>  <tr>   </tr>
  <tr>    <td ><strong>A positive test case</strong></td>    
          <td>The list shows all fields of the system.</td>  </tr>
  <tr>    <td><strong>A negative test case</strong></td>        
          <td>The list show all fields that are assigned atleast to one tournament.</td>  </tr>
</table>

<table>
  <tr>    <th colspan="2"> User Story 7 </th>  </tr>
  <tr>    <td colspan="2" rowspan="3">As an Administrator, I want to be able to assign a judge to a tournament so that every tournament have an assigned judge.</td>  </tr>
  <tr>  </tr>  <tr>   </tr>
  <tr>    <td ><strong>A positive test case</strong></td>    
          <td>The tournament does not have an assigned judge yet.</td>  </tr>
  <tr>    <td><strong>A negative test case</strong></td>        
          <td>The tournament already has an assigned judge.</td>  </tr>
</table>


<table>
  <tr>    <th colspan="2"> User Story 8 </th>  </tr>
  <tr>    <td colspan="2" rowspan="3">As an Administrator, I want to be able to list applications so that I can manage the applications for the  users that apply to a specific tournament.</td>  </tr>
  <tr>  </tr>  <tr>   </tr>
  <tr>    <td ><strong>A positive test case</strong></td>    
          <td>The list shows the applications sent for a specific tournament.</td>  </tr>
  <tr>    <td><strong>A negative test case</strong></td>        
          <td>The list shows the applications sent for several tournaments.</td>  </tr>
</table>


<table>
  <tr>    <th colspan="2"> User Story 9 </th>  </tr>
  <tr>    <td colspan="2" rowspan="3">As an Administrator, I want to be able to accept or reject applications so users who have sent a request are informed of their participation in a tournament.</td>  </tr>
  <tr>  </tr>  <tr>   </tr>
  <tr>    <td ><strong>A positive test case</strong></td>    
          <td>The administrator change the status of the application from pending to accepted.</td>  </tr>
  <tr>    <td><strong>A negative test case</strong></td>        
          <td>The administrator add a rejected reason, but the status still in pending.</td>  </tr>
</table>


<table>
  <tr>    <th colspan="2"> User Story 10 </th>  </tr>
  <tr>    <td colspan="2" rowspan="3">As an Administrator, I want to be able to see a list of all the the tournaments of the system so I can manage easily all the tournaments of the system. </td>  </tr>
  <tr>  </tr>  <tr>   </tr>
    <tr>    <td ><strong>A positive test case</strong></td>    
          <td>The list is empty where there are not tournaments in the system.</td>  </tr>
  <tr>    <td><strong>A negative test case</strong></td>        
          <td>The list show all past tournaments of the system.</td>  </tr>
</table>

<table>
  <tr>    <th colspan="2"> User Story 11 </th>  </tr>
  <tr>    <td colspan="2" rowspan="3">As an Administrator, I want to be able to use the mean score of the reports to make the ranking from a tournament so that I can make the ranking of a tournament.</td>  </tr>
  <tr>  </tr>  <tr>   </tr>
  <tr>    <td ><strong>A positive test case</strong></td>    
          <td>The ranking shows the three pets with the highest score if all the pets have been made a report</td>  </tr>
  <tr>    <td><strong>A negative test case</strong></td>        
          <td>The ranking shows the three pets with the highest score but no report has been made for those pets yet</td>  </tr>
</table>


<table>
  <tr>    <th colspan="2"> User Story 12 </th>  </tr>
  <tr>    <td colspan="2" rowspan="3">As an Owner, I want to be able to see a list of the active tournaments so that I can know which tournaments can I apply for.</td>  </tr>
  <tr>  </tr>  <tr>   </tr>  
  <tr>    <td ><strong>A positive test case</strong></td>    
          <td>The list only shows tournaments that have not finished yet.</td>  </tr>
  <tr>    <td><strong>A negative test case</strong></td>        
          <td>The list shows the tournaments whose end date is past.</td>  </tr>
</table>


<table>
  <tr>    <th colspan="2"> User Story 13 </th>  </tr>
  <tr>    <td colspan="2" rowspan="3">As an Owner, I want to be able to register my pet on a tournament so that my pet can participate on a tournament.</td>  </tr>
  <tr>  </tr>  <tr>   </tr>
  <tr>    <td ><strong>A positive test case</strong></td>    
          <td>Register a pet with a past birthDate and a new name.</td>  </tr>
  <tr>    <td><strong>A negative test case</strong></td>        
          <td>Register a pet with a old name and a future birthDate.</td>  </tr>
</table>


<table>
  <tr>    <th colspan="2"> User Story 14 </th>  </tr>
  <tr>    <td colspan="2" rowspan="3">As an Owner, I want to see a list of the applications that I have sent for my pets so that I can check the status of the applications that I have made.</td>  </tr>
  <tr>  </tr>  <tr>   </tr>
 <tr>    <td ><strong>A positive test case</strong></td>    
          <td>The list only shows the applications made by the owner for the pets that the owner has registered.</td>  </tr>
  <tr>    <td><strong>A negative test case</strong></td>        
          <td>The list shows pet applications that the logged owner has not registered.</td>  </tr>
</table>


<table>
  <tr>    <th colspan="2"> User Story 15 </th>  </tr>
  <tr>    <td colspan="2" rowspan="3">As an Owner, I want to assign a guide to my pet so that my pet is available to participate on a tournament.</td>  </tr>
  <tr>  </tr>  <tr>   </tr>
 <tr>    <td ><strong>A positive test case</strong></td>    
          <td>A guide is assigned to the pet that does not have a guide assigned before</td>  </tr>
  <tr>    <td><strong>A negative test case</strong></td>        
          <td>The pet already has a guide assigned</td>  </tr>
</table>


<table>
  <tr>    <th colspan="2"> User Story 16 </th>  </tr>
  <tr>    <td colspan="2" rowspan="3">As an Owner, I want to be able to have access to the reports when the tournament has finished so that I can know my pet’s rating.</td>  </tr>
  <tr>  </tr>  <tr>   </tr>
 <tr>    <td ><strong>A positive test case</strong></td>    
          <td>The list shows the reports that have been made for the tournament when the end date of this is past</td>  </tr>
  <tr>    <td><strong>A negative test case</strong></td>        
          <td>It shows a list of reports of a tournament that has not yet finished</td>  </tr>
</table>


<table>
  <tr>    <th colspan="2"> User Story 17 </th>  </tr>
  <tr>    <td colspan="2" rowspan="3">As an Owner, I want to see a list of the reports of my pets so that so that I can see the rating that they had in the past tournaments.</td>  </tr>
  <tr>  </tr>  <tr>   </tr>
 <tr>    <td ><strong>A positive test case</strong></td>    
          <td>The list shows the reports of the pets that the owner has registered in the system</td>  </tr>
  <tr>    <td><strong>A negative test case</strong></td>        
          <td>The list shows the reports of other pets that the owner has not registered.</td>  </tr>
</table>


<table>
  <tr>    <th colspan="2"> User Story 18 </th>  </tr>
  <tr>    <td colspan="2" rowspan="3">As a Jugde, I want to be able to create a report of a pet that participated in a tournament so that I can publish the score a pet has obtained.</td>  </tr>
  <tr>  </tr>  <tr>   </tr>
 <tr>    <td ><strong>A positive test case</strong></td>    
          <td>Create a report with valid ticket and a score beetween 0 and 100.</td>  </tr>
  <tr>    <td><strong>A negative test case</strong></td>        
          <td>Create a report with a negative score.</td>  </tr>
</table>


<table>
  <tr>    <th colspan="2"> User Story 19 </th>  </tr>
  <tr>    <td colspan="2" rowspan="3">As a Jugde, I want to be able to see a table with all the tournaments where I have to write reports so that I can know in which tournaments I have to write reports.</td>  </tr>
  <tr>  </tr>  <tr>   </tr>
 <tr>    <td ><strong>A positive test case</strong></td>    
          <td>The list only shows the tournaments where the logged judge have to write reports.</td>  </tr>
  <tr>    <td><strong>A negative test case</strong></td>        
          <td>The list only shows all the tournaments of the system.</td>  </tr>
</table>


<table>
  <tr>    <th colspan="2"> User Story 20 </th>  </tr>
  <tr>    <td colspan="2" rowspan="3">As a Jugde, I want to be able to see a list with my reports  so that I can manage easily all the reports that I have made.</td>  </tr>
  <tr>  </tr>  <tr>   </tr>
 <tr>    <td ><strong>A positive test case</strong></td>    
          <td>The list only shows the reports that the jugde has made.</td>  </tr>
  <tr>    <td><strong>A negative test case</strong></td>        
          <td>The list only shows all the reports of the system.</td>  </tr>
</table>


<table>
  <tr>    <th colspan="2"> User Story 21 </th>  </tr>
  <tr>    <td colspan="2" rowspan="3">As a Guide, I want to be able to see a list with the pets that I have been assigned so that I can know the data of the pets that I train.</td>  </tr>
  <tr>  </tr>  <tr>   </tr>
 <tr>    <td ><strong>A positive test case</strong></td>    
          <td>The list only shows the pets assigned to the guide.</td>  </tr>
  <tr>    <td><strong>A negative test case</strong></td>        
          <td>The list shows pets that are not assigned to the guide.</td>  </tr>
</table>


<table>
  <tr>    <th colspan="2"> User Story 22 </th>  </tr>
  <tr>    <td colspan="2" rowspan="3">As a Guide, I want to be able to see a list with the reports of the pets that I have assigned to me so that I can know the rating of the pets that I train.</td>  </tr>
  <tr>  </tr>  <tr>   </tr>
 <tr>    <td ><strong>A positive test case</strong></td>    
          <td>The list only shows reports of the pets assigned to the guide.</td>  </tr>
  <tr>    <td><strong>A negative test case</strong></td>        
          <td>The list shows reports of pets that are not assigned to the guide.</td>  </tr>
</table>




