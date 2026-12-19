EX-04 Slot Time Table using CSS and HTML

AIM

To write a html webpage page to display your slot timetable.

ALGORITHM

STEP 1
Create a Django-admin Interface.

STEP 2
Create an App inside the Django project.

STEP 2
Create a static folder uder the created App and insert HTML code.

STEP 3
Create a simple table using <table> tag in html with the relevant attributes.

STEP 4
Add rows using table row tag.

STEP 5
Add your course schedule using table tag.

STEP 6
Execute the program using runserver command.
# PROGRAM
```
<!DOCTYPE html>
<html>
<head>
    <title>Bhavana Timetable</title>
</head>

<body>

<center>
    <img src="WhatsApp Image 2026-12-06 at 10.54.32 AM.jpeg" width="1000" alt="Saveetha College Logo">
</center>

<h3 align="center">
    SLOT TIME TABLE - Bhavana M (26019290)
</h3>

<table align="center" border="5" cellpadding="6"
       cellspacing="2" bgcolor="cyan">

<tr>
    <th bgcolor="yellow">DAY</th>
    <th bgcolor="yellow">8:00-9:45</th>
    <th bgcolor="yellow">9:45-11:15</th>
    <th bgcolor="yellow">11:15-12:15</th>
    <th bgcolor="yellow">12:15-1:15</th>
    <th bgcolor="yellow">1:15-2:45</th>
    <th bgcolor="yellow">3:00-4:30</th>
</tr>

<tr>
    <th>MONDAY</th>
    <td>DIGITAL ELECTRONICS</td>
    <td>PYTHON PROGRAMMING</td>
    <td>MENTOR MEET</td>
    <td>LUNCH</td>
    <td>FREE SLOT</td>
    <td>FREE SLOT</td>
</tr>

<tr>
    <th>TUESDAY</th>
    <td>COMMUNICATIVE ENGLISH</td>
    <td>COMMUNICATIVE ENGLISH</td>
    <td>MENTOR MEET</td>
    <td>LUNCH</td>
    <td>FUNDAMENTAL OF WEB APPLICATION</td>
    <td>ENGINEERING DESIGN AND MODELLING</td>
</tr>

<tr>
    <th>WEDNESDAY</th>
    <td>STATISTICS AND NUMERICAL METHODS</td>
    <td>FREE SLOT</td>
    <td>MENTOR MEET</td>
    <td>LUNCH</td>
    <td>FREE SLOT</td>
    <td>FUNDAMENTAL OF WEB APPLICATION</td>
</tr>

<tr>
    <th>THURSDAY</th>
    <td>PYTHON PROGRAMMING</td>
    <td>FREE SLOT</td>
    <td>MENTOR MEET</td>
    <td>LUNCH</td>
    <td>FUNDAMENTAL OF WEB APPLICATION</td>
    <td>FREE SLOT</td>
</tr>

<tr>
    <th>FRIDAY</th>
    <td>PYTHON PROGRAMMING</td>
    <td>FREE SLOT</td>
    <td>LUNCH</td>
    <td>MENTOR MEET</td>
    <td>FREE SLOT</td>
    <td>FREE SLOT</td>
</tr>

<tr>
    <th>SATURDAY</th>
    <td>STATISTICS AND NUMERICAL METHODS</td>
    <td>DIGITAL ELECTRONICS</td>
    <td>LUNCH</td>
    <td>FREE SLOT</td>
    <td>FREE SLOT</td>
    <td>ENGINEERING DESIGN AND MODELLING</td>
</tr>

</table>

<br><br>

<table border="5" cellpadding="10" cellspacing="2" align="center">

<tr>
    <th>S.NO</th>
    <th>SUBJECT NAME</th>
</tr>

<tr>
    <th>1.</th>
    <td>PYTHON PROGRAMMING</td>
</tr>

<tr>
    <th>2.</th>
    <td>ENGINEERING DESIGN AND MODELLING</td>
</tr>

<tr>
    <th>3.</th>
    <td>STATISTICS AND NUMERICAL METHODS</td>
</tr>

<tr>
    <th>4.</th>
    <td>FUNDAMENTAL OF WEB APPLICATION</td>
</tr>

<tr>
    <th>5.</th>
    <td>DIGITAL ELECTRONICS</td>
</tr>

<tr>
    <th>6.</th>
    <td>COMMUNICATIVE ENGLISH</td>
</tr>

</table>

<br><br>

<table border="5" cellpadding="7" cellspacing="2" align="center">

<tr>
    <th>S.NO</th>
    <th>SUBJECT CODE</th>
    <th>SUBJECT NAME</th>
</tr>

<tr>
    <th>1.</th>
    <td>19AI301</td>
    <td>PYTHON PROGRAMMING</td>
</tr>

<tr>
    <th>2.</th>
    <td>19AI302</td>
    <td>ENGINEERING DESIGN AND MODELLING</td>
</tr>

<tr>
    <th>3.</th>
    <td>19MA211</td>
    <td>STATISTICS AND NUMERICAL METHODS</td>
</tr>

<tr>
    <th>4.</th>
    <td>19AI414</td>
    <td>FUNDAMENTAL OF WEB APPLICATION</td>
</tr>

<tr>
    <th>5.</th>
    <td>19EE404</td>
    <td>Digital Electronics</td>
</tr>

<tr>
    <th>6.</th>
    <td>19EN101</td>
    <td>Communicative English</td>
</tr>

</table>

</body>
</html>
```
OUTPUT
<img width="1600" height="682" alt="WhatsApp Image 2026-12-07 at 10 49 02 AM" src="https://github.com/user-attachments/assets/7d79b3a0-d6f6-43b1-85aa-5679a9bad5d9" />
<img width="1600" height="839" alt="WhatsApp Image 2026-12-07 at 10 49 17 AM" src="https://github.com/user-attachments/assets/6eedb8d0-775c-47c9-b6a1-df8c15482a94" />

 
RESULT

The program for creating slot timetable using basic HTML tags is executed successfully.


