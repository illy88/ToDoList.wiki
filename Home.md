Welcome to the ToDoList wiki!
the class has an attribute common to all functions that retains the name of the file where you save the list actions
there are various functions that can be invoked when creating a class object:
* h() help function to have a list of all possible actions 
* a(param:title) function to add to the list an action to be performed this will be saved with a progressive id, a timestamp and by default as not done
* ls() function to show all the actions on the file with id, timestamp and its status in descending order with respect to the timestamp
* d(param:id) function to delete the chosen action via id 
* t(param:id) changes the status from done to not done and in reverse
* e(param:id, title) function to modify an action already in the file 
* s(param:variable) function for searching for the past value with relative display of any records found

all actions are saved in a text file of type.txt
the function a(param:title) before insertion in the file checks the validity of the past title as it must have a number of characters greater than 5, this value can be easily changed in the code by changing the parameter within the validation function
