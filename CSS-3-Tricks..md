# Trick one

```
* Shorthand CSS */
.demo-p {
	font: italic bold 13px/1.5em Arial, sans-serif;
	background-color: #ccc;
	padding: 1em 2em;
}

```



#trick 2 selectioiin of the text to change background color

```
::selection {
	background-color: red;
	color: white;
}

::-moz-selection {
	background-color: red;
	color: white;
}

```

# placeholder change color
```
::-webkit-input-placeholder {
	color: blue;
}

::-moz-placeholder {
	color: red;
}

:-ms-input-placeholder {
	color: green;
}


#remove outline 
```
a:focus,
input[type="text"] {
	outline: none;
}
```


