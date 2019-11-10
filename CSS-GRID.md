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

# Explicit and Implicit Grid
1. html
```
<!DOCTYPE html>
<html>
<head>
	<title></title>
	<link rel="stylesheet" type="text/css" href="ExplicitandImplicitGrid.css">
</head>
<body>
	<div class="wrapper">
	  <div class="box a">A</div>
	  <div class="box b">B</div>
	  <div class="box c">C</div>
	  <div class="box d">D</div>
	  <div class="box e">E</div>
	</div>
</body>
</html>
```

1. css
```
	 body{
	 	margin: 40px;
	 }

	 .wrapper {
	 	display: grid;
	 	grid-gap: 10px;
	 	grid-template-columns: 100px 100px 100px;
	 	grid-auto-columns: 100px;
	 	background-color: #fff;
	 	color: #444;
	 }

	 .box {
	 	 background-color: #444;
        color: #fff;
        border-radius: 5px;
        padding: 20px;
        font-size: 150%;
	 }

	 .a {
	 	grid-column: 1 / 3; /*column 1 and column 2*/
	 	grid-row: 1;  /*1st row*/
	 }

	 .b {
	 	grid-column: 3;
	 	grid-row: 1 / 3; /*row 1 and row 2*/
	 }

	.c {
		grid-column: 1;
		grid-row: 2;
	}
	.d {
		grid-column: 2;
		grid-row: 2;
	}
	
	.e {
		grid-column: 4;
		grid-row:  1 / 4
	}
	







```
# Grid auto-placement
1. html
```
<!DOCTYPE html>
<html>
<head>
	<title></title>
	<link rel="stylesheet" type="text/css" href="Grid-auto-placement.css">
</head>
<body>
<div class="wrapper">
  <div class="box box1">1</div>
  <div class="box box2">2</div>
  <div class="box">3</div>
  <div class="box">4</div>
  <div class="box">5</div>
  <div class="box">6</div>
  <div class="box">7</div>
  <div class="box">8</div>
  <div class="box">9</div>
  <div class="box">10</div>
  <div class="box">11</div>
  <div class="box">12</div>
</div>
</body>
</html>
```
1. css
```


	body{
		margin: 40px;
	}


	.box {
		background-color: #444;
		color: #fff;
		border-radius: 5px;
		padding: 20px;
  		font-size: 150%;
	}

	.box:nth-child(even){
		background-color: #ccc;
		color: #000;
	}
	
	.wrapper {
		width: 600px;
		display: grid;
		grid-gap: 10px;
		grid-template-columns: repeat(6, 100px); /*6 columns*/
	}
```