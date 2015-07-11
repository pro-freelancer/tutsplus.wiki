```
<form>
			<label for="fname">First Name</label><input name="fname" id="fname" type="text" required pattern="^[a-zA-Z][a-zA-Z0-9-_\.]{1,20}$"><br>
			<label for="lname">Last Name</label><input name="lname" id="lname" type="text" required><br>
			<label for="ssn">Social Security Number</label><input name="ssn" id="ssn" type="text" pattern="^(\d{3}-?\d{2}-?\d{4}|XXX-XX-XXXX)$" title="Please enter a valid ssn"><br>
			<label for="email">Email Address</label><input name="email" id="email" type="email" required><br>
			<button type="submit">Submit</button>
		</form>
```

