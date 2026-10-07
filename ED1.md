Need statement:
To develop a photogrammetry-based system that captures multiple images of an object from different angles and uses them to generate an accurate 3D model. The system should detect common features between images, maintain sufficient image overlap, estimate the camera-to-object distance, and provide reliable measurements of the object's dimensions, shape, and geometry. It should minimize manual measurement effort while supporting digital documentation, inspection, analysis, and visualization.

1.1Questions and answers:

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/anupa/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/anupa/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"Aptos Narrow", sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{font-size:10.0pt;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	border:1.0pt solid black;
	background:#8DB5F8;
	mso-pattern:black none;
	white-space:normal;}
.xl66
	{font-weight:700;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	border-top:1.0pt solid black;
	border-right:1.0pt solid black;
	border-bottom:1.0pt solid black;
	border-left:1.0pt solid #CCCCCC;
	background:#8DB5F8;
	mso-pattern:black none;
	white-space:normal;}
.xl67
	{font-size:10.0pt;
	font-weight:700;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	border-top:1.0pt solid black;
	border-right:1.0pt solid black;
	border-bottom:1.0pt solid black;
	border-left:1.0pt solid #CCCCCC;
	background:#8DB5F8;
	mso-pattern:black none;
	white-space:normal;}
.xl68
	{font-size:10.0pt;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	text-align:right;
	border-top:1.0pt solid #CCCCCC;
	border-right:1.0pt solid black;
	border-bottom:1.0pt solid black;
	border-left:1.0pt solid black;
	background:#D8D8D8;
	mso-pattern:black none;
	white-space:normal;}
.xl69
	{color:#434343;
	font-size:10.0pt;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	border-top:1.0pt solid #CCCCCC;
	border-right:1.0pt solid black;
	border-bottom:1.0pt solid black;
	border-left:1.0pt solid #CCCCCC;
	background:#D8D8D8;
	mso-pattern:black none;
	white-space:normal;}
.xl70
	{font-size:10.0pt;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	border-top:1.0pt solid #CCCCCC;
	border-right:1.0pt solid black;
	border-bottom:1.0pt solid black;
	border-left:1.0pt solid #CCCCCC;
	background:#D8D8D8;
	mso-pattern:black none;
	white-space:normal;}
.xl71
	{font-size:10.0pt;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	border-top:1.0pt solid #CCCCCC;
	border-right:1.0pt solid black;
	border-bottom:1.0pt solid black;
	border-left:1.0pt solid #CCCCCC;
	background:#D2F1DA;
	mso-pattern:black none;
	white-space:normal;}
-->
</style>
</head>

<body link="#467886" vlink="#96607D">


  | Questions | Answers | Objective | Function | Constraint
-- | -- | -- | -- | -- | --
1 | Does it captures images? | it captures images |   | yes |  
2 | Does it capture multiple images   of an object from different angles? | it captures the 360 degree   images | yes |   |  
3 | It should be accuracy depends on   the camera resolution and callibration | accracy depends on camera   resolution,callibration and lens quality |   |   | yes
4 | it should detect the features? | it detects common features |   | yes |  
5 | it should generate an accurate   3d model of object? | it generates an accurate 3d   model | yes |   |  
6 | it should require proper   lightening to capture clear and consistant images? | yes proper and uniform lighting   required |   |   | yes
7 | it should recognize 3d   reconstruction? | yes it reconstructs 3D shapes |   | yes |  
8 | it should measure the   dimensions,shapes and geometry of object? | yes it measures |   | yes |  
9 | the object must remain   stationary during image capture? | yes its stationary |   |   | yes
10 | it should reduce time and effort   required for manual measurement? | yes it does | yes |   |  
11 | it should be portable? | yes |   |   | yes
12 | it should store image for long   term? | it stores |   |   | yes
13 | it should store the images   manually with date and time? | it stores with date and time |   |   | yes
14 | it should provide the digital   data useful for design inspection,documentation and analysis? | it provides | yes |   |  
15 | it should process a large number   of images may require considerable computing power and storage? | it has that much computing power   and storage |   |   | yes
16 | it should be visualized   prototype for customer? | yes |   |   | yes
17 | It should have sufficient   overlap between images to match common points? | it will have sufficient overlap |   |   | yes
18 | it should create maps   orthophotos and terrain models? | yes it creates |   | yes |  
19 | it should estimate the gap   between object and camera? | it estimates | yes |   |  
20 | it should be transparent   ,reflective or very dark surfaces can be difficult to scan accurately? | it is |   |   | yes



</body>

</html>


1.2Basic surevy and requirements:

<img width="695" height="504" alt="WhatsApp Image 2026-10-05 at 3 08 32 PM" src="https://github.com/user-attachments/assets/81a55234-8132-474b-b3b5-15c705776570" />
1.3Identify the clients objectives:
Step 1: Prepare a list of design objectives
Table 3: Objectives identified
<img width="1210" height="803" alt="WhatsApp Image 2026-10-05 at 3 28 33 PM" src="https://github.com/user-attachments/assets/0d9ab3c0-4798-4da4-8401-a191a79ec8cb" />




Problem Definition Version 1.1

To develop a photogrammetry-based system that captures multiple images of an object from different angles to cover 360 degrees, uses them to generate an accurate 3D model, estimates the camera-to-object distance, minimizes time and effort required for manual measurement, and provides reliable digital data useful for design, inspection, documentation and analysis.
1.4 Identifying constraints
Step 1: Prepare a list of design constraints
Table 4: Identifying constraints
<img width="1600" height="896" alt="image" src="https://github.com/user-attachments/assets/226cf24b-f2e0-449f-a6bc-916906df79d5" />



Problem Definition version 1.2
To develop a photogrammetry-based system that captures multiple images of an object from different angles to cover 360 degrees, uses them to generate an accurate 3D model, estimates the camera-to-object distance, minimizes time and effort required for manual measurement, and provides reliable digital data useful for design, inspection, documentation and analysis.
The system accuracy is constrained by camera resolution, calibration and lens quality, and requires proper and uniform lighting to capture clear images while the object remains stationary. It must maintain sufficient image overlap to match common points, and transparent, reflective or very dark surfaces remain difficult to scan accurately. The system should be portable, must store images for long-term with date and time stamping, provide a visualized prototype for the customer, and must have considerable computing power and storage to process a large number of images.
1.5 Establish function's
Step 1: Prepare a list of design functions
Table 5: Identified functions
<img width="1600" height="654" alt="image" src="https://github.com/user-attachments/assets/72dcbcec-89c1-4359-9871-d512b6cebbd3" />

Problem Definition version 1.3
To develop a photogrammetry-based system that captures multiple images of an object from different angles to cover 360 degrees, uses them to generate an accurate 3D model, estimates the camera-to-object distance, minimizes time and effort required for manual measurement, and provides reliable digital data useful for design, inspection, documentation and analysis.
The system accuracy is constrained by camera resolution, calibration and lens quality, and requires proper and uniform lighting to capture clear images while the object remains stationary. It must maintain sufficient image overlap to match common points, and transparent, reflective or very dark surfaces remain difficult to scan accurately. The system should be portable, must store images for long-term with date and time stamping, provide a visualized prototype for the customer, and must have considerable computing power and storage to process a large number of images.
To develop a system that captures images, detects common features between them, performs 3D reconstruction of shapes, measures the dimensions, shape and geometry of the object, and creates maps, orthophotos and terrain models.





















