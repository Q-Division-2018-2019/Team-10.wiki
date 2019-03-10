1.	Designers: Praveen Kadar, Ravitej S J, Sanju Patil, Sreejith S
2.	Clients: Mr. Vinay Talageri
3.	Users: Mr. Vinay Talageri

***
## Questions asked to the client/designer's objective/functions of the machine
***     
Here, O- Objective 
      C- Constraint 
      F- Function 

***

|Sl.No|                Questions                           |Answers|Category|
|-----|----------------------------------------------------|-------|--------|
|1|	What are the types of objects the machine can sort?|Beads of different colour|O|
|2|     What should be the age group of the user?          |People of all the age group|O|
|3|     Should the sorting bot be portable?                |Yes, it must be light-weight|O| 
|4|	Should the sorting bot be automatic?               |Yes, it should start sorting when a button is pressed|O|
|5|	How many beads must be sorted in a minute?         |10-12 beads must be sorted in a minute|C|  
|6|     What is the cost limit?                            |Below Rs.3000|C| 
|7|     How many beads do you want to store in the container?  |Not more than 30|C|
|8|	What should be the size of the beads?              |Diameter must be less than 10 mm|C| 
|9|	What are the dimensions of the sorting bot?        |Approximately 60×40×60 cm |C|
|10| 	What should be the weight of the bot?              |Less than 5 kg|C|
|11|	Should it show the sorted colour?                  |Yes|F|
|12|	Should it count the number of beads sorted?        |Yes, and the number must be displayed|F|
|13|    Should it indicate the completion of the sorting process?|Yes|F|
|14|    Do you want it to show the final tabulation of the sorted colours?|Yes, it should show the number of beads in each container of different colours|F| 
|15|    Do you want the machine to show error if the diameter of the bead is more than 4 cm?|Yes, it should show an error message on the display|F|
***

## Information obtained through basic survey and customer interaction

***
|Sl.No|Observation and from Lit. Survey|Requirements|
|-----|--------------------------------|------------|
|1|Based on the available models, the sorting bot must be portable and easy to carry/move|The weight of the bot must be less than 5 kg|
|2|People of all the age groups must be able to use the bot|It must be easy to operate|
|3|The prototype must not be too large or too small|The dimensions must be 60×40×60 cm|
|4|There should be a reliable power supply|It should have an AC power supply|
|5|The sorting process should be fast|It must sort more than 10-12 beads per minute|

***

### Identifying the client's objective
|Sl. No|Objectives|
|------|----------|
|1|The bot must sort the beads according to their colour|
|2|It must be portable|
|3|It must be automatic|
|4|It must be user-friendly|
### Pair-wise comparison chart (PCC) of the objectives
|Objectives|Sort|Portable|User-friendly|Automatic|Score|
|----------|----|--------|-------------|---------|-----|
|Sort|****|1|1|1|3|
|Portable|0|****|1|1|2|
|User-friendly|0|0|****|1|1|
|Automatic|0|0|0|****|0|

Based on the Pair-wise Comparison Chart, the objectives in their decreasing order of importance:
1. sort beads of different colour
1. portable
1. user-friendly
1. automatic

***
Based on the information gathered through interaction with client,initial survey and completing phase 1.1 The problem definition is formulated as follows

**Problem definition version 1.1**

Design a portable sorting bot to sort beads of different colours which is automatic and user-friendly.

***
### Identify constraints

1. It must weigh less than 5kg.
1. The maximum dimensions must be 60cm x 40cm x 60cm.
1. It should sort at least 4 colours.
1. The diameter of the beads must be less than 10 mm.
1. Number of beads it can store is less than 30

**Problem definition version 1.2**

Design a portable sorting bot to sort beads of different colours which is automatic and user-friendly.The bot must weigh less than 5kg and the maximum dimensions it can have is 60cm x 40cm x 60cm. It must sort at least 4 colours, the diameter of the bead must be less than 10 mm and the capacity of the main container should be less than 30.

***
### Establish functions
1. Displaying the colour of the sorted item
1. Counting the number of items sorted
1. Indication of process completion 
1. Displaying the items of each colour
1. Showing an error message if the size of the bead is more

**Problem definition version 1.3**

Design a portable sorting bot to sort beads of different colours which is automatic and user-friendly.The bot must weigh less than 5kg and the maximum dimensions it can have is 60cm x 40cm x 60cm.It must sort at least 4 colours, the diameter of the bead must be less than 10 mm and the capacity of the main container should be less than 30 beads. The bot must display the number and colour of the sorted item and should indicate the completion of the process. It must also display the number of beads in each containers and it must show an error message if the diameter of the bead is more than 4 cm.
***