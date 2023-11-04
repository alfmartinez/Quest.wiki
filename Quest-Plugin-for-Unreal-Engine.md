The "goal" of this plugin is to provide basic quest capacities to allow building complex (or not so complex) quest mechanics in a game.

It is based on several objects:
* QuestGoal
  - a "mission" that can be started, completed, aborted or failed, 
  - stands for something that the player is asked to do,
* QuestChainActor 
   - an actor that can be placed inside a level
   - can contains a series of QuestGoals that can be activated in any order you want,
   - can be started, completed or aborted/failed
* QuestManagerSubsystem
  - a GameInstance Subsystem responsible for registering currently active QuestGoals and QuestChains
  - is notified of QuestGoal status change

