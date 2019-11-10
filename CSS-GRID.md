# CSS Grid Layout
1. Html
```
<!DOCTYPE html>
<html>
<head>
	<title></title>
	<link rel="stylesheet" type="text/css" href="BasicGrid.css">
</head>
<body>
<div class="wrapper">
	<div class="box a">A</div>
	<div class="box b">B</div>
	<div class="box c">C</div>
	<div class="box d">D</div>
	<div class="box e">E</div>
	<div class="box f">F</div>	
</div>
</body>
</html>
```
1. CSS
```

	body {
		margin: 40px;
	}


	/* class wrapper*/
	.wrapper {
		display: grid;
		grid-template-columns: 100px 100px 100px;
		grid-gap: 10px;
		background-color: #fff;
		color: #444;
	}

	.box {
		background-color: #444;
		color: #fff;
		border-radius: 5px;
		padding:  20px;
		font-size: 150%;
	}


```