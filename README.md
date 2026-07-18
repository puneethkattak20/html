<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Resume Builder</title>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
  <style>
    body { font-family: Arial, sans-serif; margin: 20px; }
    form { margin-bottom: 30px; }
    label { display: block; margin-top: 10px; }
    input, textarea { width: 100%; padding: 8px; margin-top: 5px; }
    #resume { border: 1px solid #ccc; padding: 20px; }
    h2 { border-bottom: 1px solid #ccc; }
  </style>
</head>
<body>
  <h1>Resume Builder</h1>
  
  <form id="resumeForm">
    <label>Name:</label>
    <input type="text" id="name" required>
    
    <label>Email:</label>
    <input type="email" id="email" required>
    
    <label>Education:</label>
    <textarea id="education"></textarea>
    
    <label>Experience:</label>
    <textarea id="experience"></textarea>
    
    <label>Skills:</label>
    <textarea id="skills"></textarea>
    
    <button type="button" onclick="generateResume()">Generate Resume</button>
    <button type="button" onclick="downloadPDF()">Download PDF</button>
  </form>
  
  <div id="resume">
    <h2>Resume Preview</h2>
    <p><strong>Name:</strong> <span id="rName"></span></p>
    <p><strong>Email:</strong> <span id="rEmail"></span></p>
    <p><strong>Education:</strong> <span id="rEducation"></span></p>
    <p><strong>Experience:</strong> <span id="rExperience"></span></p>
    <p><strong>Skills:</strong> <span id="rSkills"></span></p>
  </div>
  
  <script>
    function generateResume() {
      document.getElementById("rName").innerText = document.getElementById("name").value;
      document.getElementById("rEmail").innerText = document.getElementById("email").value;
      document.getElementById("rEducation").innerText = document.getElementById("education").value;
      document.getElementById("rExperience").innerText = document.getElementById("experience").value;
      document.getElementById("rSkills").innerText = document.getElementById("skills").value;
    }

    function downloadPDF() {
      const { jsPDF } = window.jspdf;
      const doc = new jsPDF();

      doc.setFontSize(16);
      doc.text("Resume", 10, 10);

      doc.setFontSize(12);
      doc.text("Name: " + document.getElementById("name").value, 10, 30);
      doc.text("Email: " + document.getElementById("email").value, 10, 40);
      doc.text("Education: " + document.getElementById("education").value, 10, 50);
      doc.text("Experience: " + document.getElementById("experience").value, 10, 70);
      doc.text("Skills: " + document.getElementById("skills").value, 10, 90);

      doc.save("resume.pdf");
    }
  </script>
</body>
</html>
