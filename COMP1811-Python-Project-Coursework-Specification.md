# Overview
The overall task for this project is to design and develop a standalone application in Python for analysing 
small social networks and recommending likely new friends.
The project is an extensive application that needs to be developed and tested incrementally. The implementation 
requires the design, implementation, and testing of an object-oriented Python program that follows the specification 
below and uses custom classes (classes you have defined), appropriate data structures, and file processing. The 
specification below provides less overview on how to do the project as you are expected to come up with and design 
the solution yourself.
Your project development is the culmination of all you have learnt about Python and OOP and will showcase all your 
hard work for part one of this module. The system you develop should become a strong addition to your programming 
portfolio. Hence, you should aim to produce a system that is well-designed, robust, and useful. The system should 
operate smoothly without sluggishness or crashes and should not require instructions or a manual to use.
# Scenario and System Specifications
Social networks are made up of a set of members and connections (dyadic ties) between those members - for example,
there exists a connection between you and everyone whom you befriend/interact with within a social network. 
Facebook and WhatsApp are among the many popular social networks with which you may 
already be a member. An interesting feature of these social media sites is they
automatically recommend likely new friends (connections) for you and other members 
of the network. They use sophisticated algorithms to do so. However, to better 
understand how this feature works, your project is to simulate a social network, analyse 
connections between members, and implement a naive method to recommend the most 
likely new friend(s) to members based on the intersection of their common friends. That 
is, the person recommended for member X as a friend is the person who has the most 
friends in common with member X, but who currently is not friends with member X. Your project will also analyse 
connections between friends and produce statistics as defined in the requirements section.
The program will need to map the connections (friendships/relations) between the network members by using 
appropriate data structure(s) to represent how members relate to each other. For simplicity, the only information you 
need about each member is their name (or member ID). The map will represent the member along with the 
connections to other members (the friends each member has). The input to your program is a file containing this map 
representation and the output described in the requirements section should be displayed on the PyCharm console. 
Your program should work via the console and does not need to create a graphical user interface – Graphical User
Interface (GUI). There are no marks for creating a Windows-based application.
# System Features and Requirements
The system must provide the following features and comply with the System Specifications outlined above. All the
features below must be completed individually. All network member input and output should be via the PyCharm 
console and not via a GUI. The input must be validated for correctness, must prompt an error message if incorrect 
values are entered, and continue to ask for valid values until one is entered or "n" is entered to stop
# Task 0 – Planning and Setup (to be shown to your lab tutor as soon as possible)
i. Create a plan of how you will complete this project. The plan should show each of the features and subfeatures listed below and when you expect to complete them.
ii. Create a text file called nw_data1.txt containing a representation of a social network in the following format
(which will be used as input to your program to test your code and should be read on start-up):
• The first line of the file is an integer representing the number of members in the social network, then
• the following lines are in the form of member and friend pairs, where member and friend are represented 
by a member name OR member ID. The member/friend pairs should be listed on separate lines in the file.
• There is no limit to the number of members or relations between them in the social network. The only 
restriction is that number of member must match that determined by the integer on the first line of the file. 
For simplicity, start with smaller networks and gradually test your program with larger ones.
 Sample social network and the lines that should show in the nw_data1.txt file:
7
Adam Bob
Bob Amir
Bob Mia
Chris Zia
Mia Amir
Liz
The above is a representation of a social network that has 6 members with the following relations:
Adam is friends with Bob
Amir is friends with Bob, Mia
Bob is friends with Adam, Amir, Mia
Chris is friends with Zia
Mia is friends with Amir, Bob
Zia is friends with Chris
Liz is friends with none
Note: the network graph is for illustration only and you are not expected to draw it in your code.
iii. Consider/design the classes, methods, and data structures needed before starting to code. This 
coursework requires you to implement your program using classes so, start by considering suitable classes 
first. The think about the methods you will include in each based on the feature requirements below. Note 
that any program using classes can be written without classes, but there will be no credit for such solutions!
iv. Create additional test input files nw_data2, nw_data3, etc. containing larger social networks which you 
can later use to test and validate your program
# F1 – Feature 1: Social Network Data
Open social network file:
Get social network data:
Display social network
Get a common friend count for each member of the social network:
Recommend a friend:
Display how many friends a given member has: 
Show the members with the least number of friends and those who have no friends at all: 
Show the relationships for a given member:
Find indirect relationships (connections) between members:
