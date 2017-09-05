# Aims
* Gaining independency from CheeatahDesktop
* Support all experiments concerning eyetracking
    * Supporting for visualizing the evolution of pupillometric data
    * Supporting for visualizing of instantanious events
    * Supporting for visualizing non instantanious events
* Enabling support for cleaning tasks for eyetracking data (without associating data to a subject or experiment)

# Tasks
* Database related issues
    * In ordeer to synchronize events and eytracking data, they should  rely only on timeStamps (and not chunkTypes)
    * Fork the LiquiBase 
        * Remove 
    * Forking consist in creating an event-table, where each event should be associated to a subject
        * event table should have at least those events: pk, fk (subject), timestampBegin, timestampEnd (can be null, instantanious), typecolumn, description of event (either jason, external table)
        * ChunkType-table: names and other attributes, but without timing information
        * Mapping from all cheetah-tables to new event-table 
   

* Java related issues
    * Adapt the code to  use the new schema (DAO and DTO)
    * Check the decoupling of the support for cleaning data from subjects (cf. last aim)