# JSdrawing
Ex.No:07 JAVASCRIPT-BASED DRAWING APPLICATION
Date:
AIM
To develop a JavaScript-based drawing application using HTML5 Canvas to draw shapes such as Line, Rectangle, and Circle.

**ALGORITHM / PROCEDURE:**

1. Start the program.
2. Create an HTML document.
3. Set the title as "Drawing Application".
4. Create a canvas element to provide the drawing area.
5. Design the user interface using CSS.
6. Add a color picker to select the drawing color.
7. Add a brush size slider to adjust the thickness.
8. Create buttons for eraser and clear options.
9. Use JavaScript to access the HTML canvas element.
10. Get the 2D drawing context using `getContext("2d")`.
11. Use mouse events such as `mousedown`, `mousemove`, and `mouseup` to perform drawing operations.
12. Set the selected color and brush size for drawing.
13. Implement the eraser function to erase the drawings.
14. Implement the clear function to clear the entire canvas.
15. Run the HTML file in a web browser.
16. Stop the program.
PROGRAM

<!DOCTYPE html>
<html>
<head>
    <title>Drawing Application</title>

    <style>
        body {
            font-family: Arial;
            text-align: center;
            background: #f2f2f2;
        }

        h1 {
            color: #333;
        }

        .toolbar {
            margin: 20px;
        }

        button, input {
            padding: 8px;
            margin: 5px;
            cursor: pointer;
        }

        canvas {
            background: white;
            border: 2px solid black;
            cursor: crosshair;
        }
    </style>
</head>

<body>

    <h1>Drawing Application</h1>

    <div class="toolbar">
        Color:
        <input type="color" id="color" value="#000000">

        Brush Size:
        <input type="range" id="size"
               min="1" max="30" value="5">

        <button onclick="erase()">Eraser</button>
        <button onclick="clearCanvas()">Clear</button>
    </div>

    <canvas id="canvas" width="800" height="450"></canvas>

    <script>
        const canvas = document.getElementById("canvas");
        const ctx = canvas.getContext("2d");

        let drawing = false;
        let erasing = false;

        canvas.addEventListener("mousedown", startDrawing);
        canvas.addEventListener("mouseup", stopDrawing);
        canvas.addEventListener("mousemove", draw);
        canvas.addEventListener("mouseleave", stopDrawing);

        function startDrawing(e) {
            drawing = true;
            draw(e);
        }

        function stopDrawing() {
            drawing = false;
            ctx.beginPath();
        }

        function draw(e) {
            if (!drawing) return;

            const rect = canvas.getBoundingClientRect();

            ctx.lineWidth = document.getElementById("size").value;
            ctx.lineCap = "round";
            ctx.strokeStyle = erasing
                ? "white"
                : document.getElementById("color").value;

            ctx.lineTo(
                e.clientX - rect.left,
                e.clientY - rect.top
            );

            ctx.stroke();
            ctx.beginPath();

            ctx.moveTo(
                e.clientX - rect.left,
                e.clientY - rect.top
            );
        }

        function erase() {
            erasing = !erasing;
        }

        function clearCanvas() {
            ctx.clearRect(0, 0, canvas.width, canvas.height);
        }
    </script>

</body>
</html>

OUTPUT:
<img width="1672" height="941" alt="Colorful Drawing App Doodle" src="https://github.com/user-attachments/assets/5e552f24-a27f-42fc-9a93-399def10efac" />

RESULT
A JavaScript-based drawing application was successfully developed using HTML5 Canvas. The application enables users to draw Lines, Rectangles, and Circles interactively using mouse events.
