#Welcome to the introsde-2016-project-StorageService wiki!

## Heroku Link: https://virtual-lifecoach-storage.herokuapp.com/ws/storage?wsdl

### Storage Service
Interacts with Local Database Service and Adapter Service to answer requests via SOAP to upper layers. It can perform any request to the database and can return picture URL to upper layers.

_ General Request Schema:_

```
<soap:Envelope
xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/"
soap:encodingStyle="http://www.w3.org/2001/12/soap-encoding">
  <soap:Body xmlns:m="http://ws.soap.storage.lifecoach/">
  <m:requestName>
  	<input1>1</input1>
         <input2>
           <subelement>Element</subelement>
         </input2>
  </m:requestName>
</soap:Body>
</soap:Envelope>
```

##Derived from the Local Database

### Available SOAP requests:
All requests follow the request structure above.

 **readGoalList**

_Description: Return's a specific person's goals_ 

_Parameters: personId_


 **readGoal**

_Description: Reads one goal, specified in the parameter_

   _Parameters: goalId_


 **updateGoal**

_Description: Update a given goal_

_Parameters: goal_

_Goal XML minimal structure:_
```
<goal>
    <value>10</value>
    <measureDefinition>
      <measureType>weight<measureType>
    </measureDefinition>
</goal>
```
 **createGoal**

_Description: Add a new goal_

_Parameters: goal, personId_

 **deleteGoal**

_Description: delete goal_

_Parameters: goalId_

 **readAchievementList**

_Description: Return's a specific person's achievements (completed goals)_ 

_Parameters: personId_


 **readAchievement**

_Description: Reads one achievement, specified in the parameter_

   _Parameters: achievementId_

 **updateAchievement**

_Description: Update a given achievement_

_Parameters: achievement_

_Achievement XML structure:_
```
<achievement>
    <value>10</value>
    <completed>2010-10-10</completed>
    <measureDefinition>
      <measureType>weight<measureType>
    </measureDefinition>
</achievement>
```

 **createAchievement**

_Description: Add a new achievement_

_Parameters: achievement, personId_

 **deleteAchievement**

_Description: delete achievement_

   _Parameters: achievementId_

 **readPersonList**

_Description: Returns a list of people_
_Parameters: no_

 **readPerson**

_Description: Reads one person_

_Parameters: personId_

 **updatePerson**

_Description: Updates specified person (does not touch healthprofile)_

_Parameters: person_

_Person XML structure:_
```
<person>
    <firstname>Jon</firstname>
    <lastname>Last</lastname>
    <birthdate>2010-10-10</birthdate>
    <email>jon.last@gmail.com</email>
    <currentHealth></currentHealth>
</person>
```

 **createPerson**

_Description: Creates a person_

   _Parameters: person_

_Example:_
```
 <person>
       <firstname>Chuck</firstname>
       <lastname>Norris</lastname>
       <birthdate>1945-01-01 00:00:00</birthdate>
       <email>chuck.norris@gmail.com</email>
       <username>chuck.norris</username>
       <currentHealth>
          <measure>
               <measureValue>72.3</measureValue>
               <dateRegistered>2016-11-11<dateRegistered>
               <measureDefinition>
                     <measureType>weight</measureType>
               </measureDefinition>
          </measure>
          <measure>
               <measureValue>1272.3</measureValue>
               <dateRegistered>2016-11-11<dateRegistered>
               <measureDefinition>
                     <measureType>calories</measureType>
               </measureDefinition>
          </measure>
    </currentHealth>
</person>
```

 **deletePerson**

_Description: Deletes a person_
   _Parameters: personId_
`

 **readPersonHistory**

_Description: Returns the history measures of a type owned by a person specified in the parameter_

   _Parameters: personId, measureType_
`

 **readMeasureTypes**

_Description: Returns a list with all the measure types_

   _Parameters: no_

 **readPersonMeasure**

_Description: Reads one measure of a person_

   _Parameters: personId, measureType, mid_
`

 **savePersonMeasure**

_Description: Saves a new measure for a person_


   _Parameters: personId, measure_

_Measure XML strucuture:_
```
      <measure>
          <measureValue>72.3</measureValue>
          <dateRegistered>2016-11-11<dateRegistered>
          <measureDefinition>
               <measureType>weight</measureType>
          </measureDefinition>
     </measure>
```

**updatePersonMeasure**

_Description: Updates a measure to a person_

   _Parameters: personId, measure_

**updatePersonHistoryMeasure**

_Description: Updates a measure already in the history of a person_

   _Parameters: personId, measure_

##Derived from the Adapter Service

### Pixabay service request
 
**getPicUrl**

_Description: Returns a picture url which has tags based on given keyword_

_Parameters: topic_

Request example:
```
<soap:Envelope
xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/"
soap:encodingStyle="http://www.w3.org/2001/12/soap-encoding">
  <soap:Body xmlns:m="http://ws.soap.storageservice.lifecoach/">
  <m:getPicUrl>
  	<topic>cats</topic>
  </m:getPicUrl>
</soap:Body>
</soap:Envelope>
```

Response example:
```
<?xml version='1.0' encoding='UTF-8'?>
<S:Envelope xmlns:S="http://schemas.xmlsoap.org/soap/envelope/">
    <S:Body>
        <ns2:getPicUrlResponse xmlns:ns2="http://ws.soap.storageservice.lifecoach/">
            <picurl>
                 https://pixabay.com
                 /get/eb35b60a20f71c2ad65a5854e24f4e91e67fe2c818b5194492f7c17fa3ec_640.jpg
            </picurl>
        </ns2:getPicUrlResponse>
    </S:Body>
</S:Envelope>
```

