# 2023100000102_01_GitLab


mkdir 2023100000102_01_GitLab
2023100000102_01_GitLab
git init
git checkout -b main 



<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Git Lab</title>
  <link rel="stylesheet" href="index.css">
</head>
<body>
  <h1>Git Branching Lab</h1>
  <p>Practicing branches, merges and conflicts.</p>
  <div class="card">
    <h2>Card Title</h2>
    <p>This is a sample card component.</p>
  </div>
</body>
</html>




body {
  font-family: Arial, sans-serif;
  background-color: lightgreen;
}

h1 {
  color: #333333;
}

p {
  font-size: 16px;
}

.card {
  background-color: white;
  padding: 20px;
  border: 1px solid #cccccc;
  width: 300px;
}


git add index.css
git commit -m "branch-2: change body background to lightblue"

git add index.css
git commit -m "main: change body background to lightgreen"

git merge branch-2


body {
  font-family: Arial, sans-serif;
  background-color: lightgreen;
}


git add index.css
git commit -m "Resolve merge conflict in index.css"
