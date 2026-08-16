<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>School ID Card</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            background: #f0f2f5;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
        }

        .id-card {
            width: 350px;
            background: white;
            border-radius: 15px;
            overflow: hidden;
            box-shadow: 0 5px 20px rgba(0,0,0,0.2);
            border: 2px solid #1e3a8a;
        }

        .header {
            background: #1e3a8a;
            color: white;
            text-align: center;
            padding: 15px;
        }

        .header h2 {
            margin: 0;
            font-size: 22px;
        }

        .photo {
            text-align: center;
            margin: 20px 0;
        }

        .photo img {
            width: 100px;
            height: 120px;
            object-fit: cover;
            border: 2px solid #1e3a8a;
            border-radius: 5px;
        }

        .details {
            padding: 0 25px 20px;
        }

        .details p {
            font-size: 16px;
            margin: 12px 0;
        }

        .details strong {
            color: #1e3a8a;
        }

        .footer {
            background: #1e3a8a;
            color: white;
            text-align: center;
            padding: 10px;
            font-size: 13px;
        }
    </style>
</head>

<body>

    <div class="id-card">

        <div class="header">
            <h2>ABC HIGH SCHOOL</h2>
            <p>STUDENT ID CARD</p>
        </div>

        <div class="photo">
            <img src="student-photo.jpg" alt="Student Photo">
        </div>

        <div class="details">
            <p><strong>Name:</strong> Santhosh</p>
            <p><strong>Class:</strong> 10th</p>
            <p><strong>Section:</strong> A</p>
            <p><strong>Cell No:</strong> 9876543210</p>
            <p><strong>School Name:</strong> ABC High School</p>
            <p><strong>House Master:</strong> Mr. Ramesh</p>
        </div>

        <div class="footer">
            This ID card is property of the school
        </div>

    </div>

</body>
</html>
<a href="https://docs.google.com/forms/d/e/1FAIpQLSfkOr2gvBq9Oed0TriDP-D8Nthl6NhSV-lykSJ9aN6zmNk1Ww/viewform?usp=publish-editor">
<button>Apply Now</button>
</a>
