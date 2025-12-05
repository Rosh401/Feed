<!DOCTYPE html>
<html>
<head>
    <title>Feedback Form</title>
    <style>
        body{
            background:pink;
            display:flex;
            justify-content:center;
            align-items:center;
            height:100vh;
            margin:0;
            font-family:Arial, sans-serif;
        }
        .fb{
            background:white;
            padding:20px;
            width:300px;
            text-align:center;
        }
        input, textarea, button{
            width:200px;
            padding:9px;
            margin:8px 0;
        }
        button{
            background:green;
            color:white;
            border:none;
        }
    </style>
</head>
<body>
    <div class="fb">
        <h3>Feedback</h3>
        <input type="text" placeholder="Your Name">
        <textarea rows="3" placeholder="Your Feedback"></textarea>
        <button onclick="alert('Feedback submitted!')">Submit</button>
    </div>
</body>
</html>
