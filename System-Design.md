# System design outline
***
Things to remeber <br/>
1000 million is 1 billion (100 million x 10) is 1 billion <br/>
100 thousand x 10 gives 1 million <br/>
24x60 = 1440 minutes a day <br/>
24x60x60 = 86400 seconds a day <br/>

Start with understanding what is application for ex.Twitter <br/>
Get the requirements and goals of the system <br/>
* Functional Requirements
* Non-functional Requirements
* Extended Requirements 
<br/>
Capacity Estimation and Constraints(focus on storage and bandwidth estimates) <br/>
System APIs <br/>
High level system design <br/>
Database schema <br/>
Data Sharding <br/>
Cache <br/>
Replication and Fault Tolerance <br/>
Load Balancing <br/>
Monitoring <br/>
Extended Requirements <br/>

<br/>
<br/>

Twitter

***

For capacity <br/>
Twitter <br/>
Let say 1 billion users (total) <br/>
Active users 200 million per day <br/>
We have 100 million tweets per day  <br/>
On average each user follows 200 people <br/>

How many total tweets system generate per day : <br/>
User is visting his timeline 2 times a day and visits 5 other people per day and on average each page user sees 20 tweets <br/>
        totlausers * ((2+5)*20) => 200 million * ((2+5)*20 = 28 Billion <br/>
How many favorites <br/>
   Let say each user has 5 facorites <br/>
      totalusers * 5 => 200 million * 5 =>  1 billion favorites
   
<br/>

