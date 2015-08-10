The Config.php file contains the settings that determine questions.  If you look at the file, you'll see that there are three different types of settings.  Section Variables, Section table details, and Section Questions.   

1.	Section Variables - lets you turn sections on or off (i.e. appear or not appear in the software) 
i.	EX: $settings['Section1'] = true; 

2.	Section table details - allows you to set up the SQL lite tables where data is stored. This section is a bit trickier, but if you follow the examples you should be fine. This section is made up of two different types of questions 
a.	The Section SQL – assuming that the answer should be stored as a number, you can copy the above line and change the names Village,Cell,Sector etc with names you designate for your questions. These names should be one word with no spaces. 
i.	EX: $settings['Section1sql'] = "Id INTEGER PRIMARY KEY, Village int, Cell int, Sector datetime, District varchar(50), Patrick int"; 
b.	b. The Section Cols - This is a list of the names you designated from a) above with ‘Id’ added to the beginning. 
i.	EX: $settings['Section1cols'] = "Id,Village,Cell,Sector,District,Patrick"; 

3.	Section Questions – Here is where we actually designate the questions. Here we have an entry for each individual question. [NOTE: It is very important to list the questions in the order they appear above in the Section table details] 
i.	EX-1: $Section1[] = array('Village',1,'#',0,'hhiya sailors, what village??');
ii.	EX-2: $Section1[] = array('District',1,'A','District0','');
iii.	EX-3: $Section1[] = array('Landesa is..',2,'0|baller;1|superballer;2|awesome;',1,'');
iv.	EX-4: $Section1[] = array('Sector',1,'D','1/1/1990','');

b.	Notice that the first word is $Section1[], make sure you change this for each Section. For example you might have five lines that start $Section1[], and then 3 that start $Section2[], etc 

c.	The second half of the line contains the meat of the question. The text inside the array() describes the text of the question, type of question, answer type, default value, and introduction to the question in order separated by commas.

i.	‘Village’ or ‘Whats your size’ This is the actual text of the question (no apostrophes allowed in the text of your question)
ii.	[1 or 2] 1. Indicates a freeform entry 2. Indicates a combo-box selection 
iii.	Answer type: #=number, A=Text, D=Date,T=Time, and if dropdown input the Option list.This is done by stating the text of the option and it’s corresponding value separated by ; with a | separating options. See EX-3 above. 
iv.	Default value of the question.
v.	Introductory text to be displayed before the question. 	
