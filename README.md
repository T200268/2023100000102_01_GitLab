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
  h1 {
  text-align: center;
}
  <p>Practicing branches, merges and conflicts.</p>
  <div class="card">
    <h2>Card Title</h2>
    <p>This is a sample card component.</p>
  </div>
</body>
</html>




body {
  font-family: Arial, sans-serif;
  background-color: #f4f4f4;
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
git commit -m "branch-1: center heading styling"

git checkout main
git merge branch-1 -m "Merge branch-1 into main"
