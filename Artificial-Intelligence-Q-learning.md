# Artificial Intelligence/Q-learning for a learning Home
## Introduction  
Today home automation seems to lack of simplicity. Existing systems are often complex to use and not necessarily user friendly.  
Inspiring ourself from technologies like Nest (the Google learning thermostat), we wanted to simplify use of home automation systems.  It seems that the simplicity of use come from the system's ability to limit requests an parametrization from the user.  
  
The idea is to keep the same way things are actually working (on/off buttons on a wall, classical thermostat interface) while trying to anticipate actions of the user what will limit his need to configure things.  
  
### Example
* Every day at about 10:00pm the user sets the temperature to 66.2°F and the AI will learn such as one day he won't need to do that anymore because the temperature is set the way he likes... What if one day is different? the user just have to turn the button, the way he always had when he wanted to change a setting.

##Brief introduction to Q-Learning
Q-learning is a state machine in which you want to know what is the optimal state in which you can go from the state you are.  
Your are( in AI "you" is the agent ) in a state A, you can go to state B or C. Going to state B gives you a reward whereas going to state C gives you a punishment(negative reward). The situation is such as you will always go to state B. 