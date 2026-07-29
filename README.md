# Student_registration_form_html
<!DOCTYPE html>
<html>

<head>
    <meta charset="UTF-8">
    <title>Student Registration Form</title>
</head>

<body bgcolor="#E6F7FF" text="black">

<!-- Header -->

<div id="top">

<center>

<h1>🎓 STUDENT REGISTRATION FORM 📝</h1>

<h3>HTML5 Form Elements Experiment</h3>

<marquee behavior="alternate" scrollamount="6">

🌟 Welcome to the Student Registration Portal 🌟

</marquee>

<hr color="blue">
<hr color="lightblue">

</center>

</div>

<!-- Form -->

<center>

<table border="2"
cellpadding="20"
bgcolor="white"
width="700">

<tr>

<td>

<form>

<!-- Student Name -->

<label for="name">

👤 <b>Student Name</b>

</label>

<br><br>

<input
type="text"
id="name"
name="name"
size="40"
placeholder="Enter your full name"
pattern="[A-Za-z ]{3,40}"
required>

<br><br>

<!-- Email -->

<label for="email">

📧 <b>Email Address</b>

</label>

<br><br>

<input
type="email"
id="email"
name="email"
size="40"
placeholder="example@gmail.com"
required>

<br><br>

<!-- Mobile -->

<label for="mobile">

📱 <b>Mobile Number</b>

</label>

<br><br>

<input
type="tel"
id="mobile"
name="mobile"
size="40"
placeholder="9876543210"
pattern="[0-9]{10}"
required>

<br><br>

<!-- Student ID -->

<label for="sid">

🏷 <b>Student ID</b>

</label>

<br><br>

<input
type="text"
id="sid"
name="sid"
size="40"
placeholder="23BCS001"
required>

<br><br>

<!-- College -->

<label>

🏛 <b>College Name</b>

</label>

<br><br>

<select required>

<option value="">--Select College--</option>

<option>Karunya Institute of Technology and Sciences</option>

<option>Amrita Vishwa Vidyapeetham</option>

<option>VIT Chennai</option>

<option>VIT Vellore</option>

<option>SRM University</option>

<option>PSG College of Technology</option>

<option>Anna University</option>

<option>Others</option>

</select>

<br><br>

<!-- Password -->

<label for="password">

🔒 <b>Password</b>

</label>

<br><br>

<input
type="password"
id="password"
name="password"
size="40"
placeholder="Enter Password"
required>

<br><br>

<!-- Age -->

<label for="age">

🎂 <b>Age</b>

</label>

<br><br>

<input
type="number"
id="age"
name="age"
min="18"
max="60"
required>

<br><br>

<!-- DOB -->

<label for="dob">

📅 <b>Date of Birth</b>

</label>

<br><br>

<input
type="date"
id="dob"
name="dob"
required>

<br><br>

<!-- Gender -->

<label>

🚻 <b>Gender</b>

</label>

<br><br>

<input
type="radio"
name="gender"
value="Male"
required>

Male

<input
type="radio"
name="gender"
value="Female">

Female

<input
type="radio"
name="gender"
value="Other">

Other

<br><br>

<!-- Skills -->

<label>

💻 <b>Programming Skills</b>

</label>

<br><br>

<input
type="checkbox"
name="skills"
value="HTML">

HTML

<input
type="checkbox"
name="skills"
value="CSS">

CSS

<input
type="checkbox"
name="skills"
value="JavaScript">

JavaScript

<input
type="checkbox"
name="skills"
value="Python">

Python

<br><br>

<!-- Department -->

<label>

🏫 <b>Department</b>

</label>

<br><br>

<select required>

<option value="">--Select Department--</option>

<option>CSE</option>

<option>IT</option>

<option>ECE</option>

<option>AIDS</option>

<option>AIML</option>

</select>

<br><br>

<!-- Year -->

<label>

🎓 <b>Year of Study</b>

</label>

<br><br>

<select>

<option>I Year</option>

<option>II Year</option>

<option selected>III Year</option>

<option>IV Year</option>

</select>

<br><br>

<!-- Address -->

<label>

🏠 <b>Address</b>

</label>

<br><br>

<textarea
rows="4"
cols="45"
placeholder="Enter your address"></textarea>

<br><br>

<!-- Colour -->
<label>

🎨 <b>Choose Your Favourite Colour</b>

</label>

<br><br>

<select required>

<option value="">--Select Colour--</option>

<option>Red ❤️</option>

<option>Blue 💙</option>

<option>Green 💚</option>

<option>Yellow 💛</option>

<option>Orange 🧡</option>

<option>Pink 🩷</option>

<option>Purple 💜</option>

<option>Brown 🤎</option>

<option>Black 🖤</option>

<option>White 🤍</option>

<option>Grey 🩶</option>

<option>Cyan 🩵</option>

</select>

<br><br>

<!-- Upload Photo -->

<label>

📷 <b>Upload Passport Size Photo</b>

</label>

<br><br>

<input
type="file">

<br><br>

<!-- Upload Resume -->

<label>

📄 <b>Upload Resume</b>

</label>

<br><br>

<input
type="file">

<br><br>

<!-- Range -->

<label>

💻 <b>Programming Skill Level</b>

</label>

<br><br>

Beginner

<input
type="range"
min="0"
max="100">

Expert

<br><br>

<!-- Buttons -->

<center>

<input
type="submit"
value="Register">

&nbsp;&nbsp;&nbsp;

<input
type="reset"
value="Clear Form">

</center>

<form action="thankyou.html">

</td>

</tr>

</table>

</center>

<!-- Footer -->

<hr>

<center>

<h2>

🌟 Thank You for Visiting 🌟

</h2>

<p>

Student Registration Form using HTML5 Form Elements

</p>

<p>

📚 Learn • Code • Create • Innovate 🚀

</p>

<p>

Web Technology Lab | Experiment 2

</p>

<a href="#top">

🔝 Back to Top

</a>

</center>

</body>

</html>

// thankyou.html

<!DOCTYPE html>
<html>

<head>

<meta charset="UTF-8">

<title>Registration Successful</title>

</head>

<body bgcolor="#E8F8F5">

<center>

<br><br><br><br>

<h1>🎉 Registration Successful 🎉</h1>

<hr width="60%">

<h2>

✅ Thank You for Filling the Student Registration Form!

</h2>

<h3>

Your registration has been submitted successfully.

</h3>

<p>

We appreciate your response.

</p>

<p>

📚 Keep Learning • Keep Growing • Keep Coding 🚀

</p>

<br>

<img src="https://cdn-icons-png.flaticon.com/512/845/845646.png"
width="150"
height="150">

<br><br>

<a href="index.html">

<button>

🔙 Fill Another Form

</button>

</a>

</center>

</body>

</html>
