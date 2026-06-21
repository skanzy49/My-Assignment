<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Livinus Benard - INS205 Profile</title> 
   
    <style>
         H1 {
      Text-align: center;
      Font-size: 2.6rem;
      Font-weight: 600;
      Color: #4a15ac;
      Border-bottom: 4px solid #f63b64;
      Padding-bottom: 16px;
      Margin-bottom: 32px;
      Letter-spacing: -0.5px;
    }

    /* ----- card style sections ----- */
    Section {
      Background: #ffffff;
      Border-radius: 16px;
      Padding: 28px 30px;
      Margin-bottom: 28px;
      Box-shadow: 0 8px 20px rgba(0, 0, 0, 0.04), 0 2px 6px rgba(0, 0, 0, 0.02);
      Transition: box-shadow 0.2s;
    }

    Section:hover {
      Box-shadow: 0 12px 28px rgba(0, 0, 0, 0.06);
    }

    H2 {
      Font-size: 1.7rem;
      Font-weight: 500;
      Color: #4a15ac;
      Border-left: 6px solid #771cc2;
      Padding-left: 18px;
      Margin-bottom: 18px;
    }

    /* ----- profile details ----- */
    .detail-grid {
      Display: flex;
      Flex-wrap: wrap;
      Gap: 6px 20px;
      Margin-top: 8px;
    }

    .detail-item {
      Font-size: 1.05rem;
      Padding: 4px 0;
    }

    .detail-item strong {
      Font-weight: 600;
      Color: #0f172a;
      Min-width: 120px;
      Display: inline-block;
    }

    .bio-text {
      Margin-top: 16px;
      Font-size: 1.05rem;
      Background: #f8faff;
      Padding: 16px 20px;
      Border-radius: 12px;
      Border-left: 4px solid #3b82f6;
        }

        #send-btn {
    
            Display: inline-block;
            Padding: 12px 28px;
            Color: rgb(15, 48, 236);
            Text-decoration: none;
            Border-radius: 5px;
            Font-weight: bold;
            Font-size: 16px;
            Border: none;
            Cursor: pointer;
        }


    </style>

</head>
<body>
  <h1>Welcome to my INS205 Page</h1>  
  <section>
    <h2>About Me</h2>
    <p><strong>Full Name:</strong>Livinus Benard</p>
    <p><strong>Department:</strong>Computer Science</p>
    <p><strong>Matriculation Number:</strong>UJ/2024/NS/0209</p>
    <p><strong>Level:</strong>200 Level</p>
    <p>Hard working, God fearing student with the zeal to pass this course with flying colour </p>
  </section>
  
  <section>
    <h2>About this Page</h2>
    <p>This page demonstrates fundamental HTML and CSS  skill. A beginner page.
        My aim is to get better and better on till i can create a proper page
    </p>
  </section>

    <section>
        <h2>Contact Me</h2>
        <a href="mailto:2024ns0209@unijos.com" id="send-btn"> Send Email</a>
    </section>

    <script>
    /* -------------------------------------------------------
       Matric-number → button colour
       Replace the matric value below with your own number.
       ------------------------------------------------------- */
    const matric = "UJ/2024/NS/0209"; 

    /* CHANGE NOTHING BEYOND THIS POINT - CHANGE NOTHING BEYOND THIS POINT */ 

    function hashString(str) {
        let hash = 0;
        for (let i = 0; i < str.length; i++) {
            hash = (hash * 31 + str.charCodeAt(i)) >>> 0;
        }
        return hash;
    }

    // Normalise input
    const normalised = matric.trim().toUpperCase();

    // Map the hash to a hue value between 0 and 359 degrees
    const hue = hashString(normalised) % 360;

    // Build an HSL colour: fixed saturation & lightness, varying hue
    const buttonColour = `hsl(${hue}, 65%, 45%)`;

    // Apply the colour to the Send Email button
    document.getElementById("send-btn").style.background = buttonColour;
</script>

</body>
</html>
