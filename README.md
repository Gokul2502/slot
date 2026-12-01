# Ex02 Time Table
## Date:21-11-2026
## AIM
To write a html webpage page to display your slot timetable.

## ALGORITHM
### STEP 1
Create a Django-admin Interface.

### STEP 2
Create an App inside the Django project.

### STEP 2
Create a static folder uder the created App and insert HTML code.

### STEP 3
Create a simple table using ```<table>``` tag in html with the relevant attributes.

### STEP 4
Add rows using ```<tr>``` tag.

### STEP 5
Add your course schedule using ```<td>``` tag.

### STEP 6
Execute the program using runserver command.

## PROGRAM
```
<html>
    <head>
        <title>Web Application</title>
    </head>
    <body>
        <table align="center" border="2" bgcolor="silver" cellspacing="5" cellpadding="5">
            <center>
            <img src ="C:\Users\acer\slot\gokul\logoapp\static\logo.png" height="150" width="400">
            </center>
            <br></br>
            <caption align="center">COLLEGE TIME TABLE-GOKUL K(26017366)</caption>
            <tr>
                <th bgcolor="beige">Time</th>
                <th bgcolor="beige">8:00-9:30</th>
                <th bgcolor="beige">9:45-11:14</th>
                <th bgcolor="beige">11:30-12:15</th>
                <th bgcolor="beige">1:15-2:45</th>
                <th bgcolor="beige">3:00-4:29</th>
                </tr>
            <tr>
                <td align="center" bgcolor="gold">Monday</td>
                <td align="center" bgcolor="gold">CA</td>
                <td align="center" bgcolor="gold">CALCULAS</td>
                <td align="center" bgcolor="gold">MENTOR MEET</td>
                <td align="center" bgcolor="gold">-</td>
                <td align="center" bgcolor="gold">EDM</td>
            </tr>
            <tr>
                <td align="center" bgcolor="gold">Tuesday</td>
                <td align="center" bgcolor="gold">ENGLISH</td>
                <td align="center" bgcolor="gold">ENGLISH</td>
                <td align="center" bgcolor="gold">MENTOR MEET</td>
                <td align="center" bgcolor="gold">CALCULAS</td>
                <td align="center" bgcolor="gold">EDM</td>
            </tr>
            <tr>
                <td align="center" bgcolor="gold">Wednesday</td>
                <td align="center" bgcolor="gold">-</td>
                <td align="center" bgcolor="gold">-</td>
                <td align="center" bgcolor="gold">MENTOR MEET</td>
                <td align="center" bgcolor="gold">-</td>
                <td align="center" bgcolor="gold">PYTHON PROGRAM</td>
            </tr>
            <tr>
                <td align="center" bgcolor="gold">Thursday</td>
                <td align="center" bgcolor="gold">CDS</td>
                <td align="center" bgcolor="gold">-</td>
                <td align="center" bgcolor="gold">MENTOR MEET</td>
                <td align="center" bgcolor="gold">-</td>
                <td align="center" bgcolor="gold">BEEE</td>
            </tr>
            <tr>
                <td align="center" bgcolor="gold">Friday</td>
                <td align="center" bgcolor="gold">CA</td>
                <td align="center" bgcolor="gold">-</td>
                <td align="center" bgcolor="gold">MENTOR MEET</td>
                <td align="center" bgcolor="gold">WEB</td>
                <td align="center" bgcolor="gold">PYTHON PROGRAM</td>
            </tr>
            <tr>
                <td align="center" bgcolor="gold">SATURDAY</td>
                <td align="center" bgcolor="gold">-</td>
                <td align="center" bgcolor="gold">WEB</td>
                <td align="center" bgcolor="gold">MENTOR MEET</td>
                <td align="center" bgcolor="gold">WEB</td>
                <td align="center" bgcolor="gold">PYTHON PROGRAM</td>
            </tr>
        </table>
        <br>
        <table align="center" border="2" bgcolor="beige" cellspacing="5" cellpadding="5">
            <tr>
                <th bgcolor="lavender">S.NO</th>
                <th bgcolor="lavender">Subject Code</th>
                <th bgcolor="lavender">Subject Name</th>
            </tr>
            <tr>
                <td bgcolor="lavender">1</td>
                <td bgcolor="lavender">19CA505</td>
                <td bgcolor="lavender">Computer Architecture</td>
            </tr>
            <tr>
                <td bgcolor="lavender">2</td>
                <td bgcolor="lavender">19MA201</td>
                <td bgcolor="lavender">calculas and matrics algebra</td>
            </tr>
            <tr>
                <td bgcolor="lavender">3</td>
                <td bgcolor="lavender">19AI414</td>
                <td bgcolor="lavender">Fundamental and Web Application development</td>
            </tr><tr>
                <td bgcolor="lavender">4</td>
                <td bgcolor="lavender">19PY909</td>
                <td bgcolor="lavender">Python programming</td>
            </tr>
            <tr>
                <td bgcolor="lavender">5</td>
                <td bgcolor="lavender">3R1-3</td>
                <td bgcolor="lavender">Communicative English</td>
            </tr>
            <tr>
                <td bgcolor="lavender">6</td>
                <td bgcolor="lavender">19AI302</td>
                <td bgcolor="lavender">Engineering design and modelling</td>
            </tr>
            <tr>
                <td bgcolor="lavender">7</td>
                <td bgcolor="lavender">19EE305</td>
                <td bgcolor="lavender">BEEE</td>
            </tr>
        </table>
    </body>

</html>
```


## OUTPUT
![alt text](<Screenshot 2026-12-01 201532.png>)


## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
