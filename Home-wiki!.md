# Section A: Description: give a detailed description of how your system works including:

A.1) State of System: The Whole project works but there are functions such as the Find that I did not manage to implement, There is some code there but the logic behind does not provide results required for this Project. Since I used a TreeMap, it's pre-sorted in a way although that does not matter since the function should be looking at the last name in order to grab a key but since I created my TreeMap with my object class, I could not find a way to find values and grab the exact key in order to display it to the console. Perhaps this would've been easier if I used a List of Strings.


A.2) List of Classes: with a brief description of purpose, discuss any data structures/algorithms used for their efficiency in relation to the main operations of our menu - loading, addition, removal, find, listing, saving. Use O(n) terminonlogy, where n is the number of entries.

**Menu** - This features a few functions that help the program function, this only function that is called in main and the rest of the classes are embedded inside the switch statements needed for user control flow.

**AddressBook** -  AddressBook features a Treemap data structure which takes Integers for the Key and AddressEntry objects for each entry in the address book, I decided to use TreeMaps due to their sorting nature and their O(log n) time in setting objects in place. 

**addressEntry** - This is a class that features all the necessary setters and getters in order to pass this object into the TreeMap. 

# Section B: JavaDoc URL: [JavaDoc URL](https://cmorales1995.github.io/AddressBookApplication/)
<img width="1433" alt="Screenshot 2024-02-27 at 6 01 06 AM" src="https://github.com/cmorales1995/AddressBookApplication/assets/124088173/987a6ee1-7218-4d9b-9870-1a511f7bfcc8">

# Section C: UML/Design: contains the following
C.1) UML Class Hierarchy Diagram: showing Hierarchy and Cardinality and Object Associations for this project.
<img width="859" alt="UML" src="https://github.com/cmorales1995/AddressBookApplication/assets/124088173/883d52d0-c48b-4c0e-b73a-9490f6af4c0b">

# Section D: Working Screenshots: screenshots showing your Java Application working (capture screen dumps into a word document) for the following cases:
[Project 1 By Cesar Morales - Work instances.pdf](https://github.com/cmorales1995/AddressBookApplication/files/14421027/Project.1.By.Cesar.Morales.-.Work.instances.pdf)

[Project 1 By Cesar Morales - Work instances.docx](https://github.com/cmorales1995/AddressBookApplication/files/14421052/Project.1.By.Cesar.Morales.-.Work.instances.docx)



# Section E: Commit History [ Screen shots showing the GitHub repository commit]
<img width="931" alt="Screenshot 2024-02-27 at 5 58 32 AM" src="https://github.com/cmorales1995/AddressBookApplication/assets/124088173/12833246-7435-42f9-97b8-31ee630a4986">


# Section F: Demonstrate ProjectCreate YouTUBE video and give link in this section - The video must have a clearly visible screen and text AND must include audio. You need to actively run your code and step through the steps discussed in D.1- D.4 which will show the full use of the program.
https://youtu.be/FHDvOIhLMTs