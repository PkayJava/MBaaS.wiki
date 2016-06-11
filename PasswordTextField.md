**Javascript**

	/*
	Page onInitialize
	*/
	function onInitialize(requestCycle, jdbcTemplate, factory, userModel) {
	  var form = factory.createForm("form");
	  var passwordTextField = factory.createPasswordTextField(form, "passwordTextField", factory.createPropertyModel(userModel,"passwordTextField"));
	}

	/*
	Page onBeforeRender
	*/
	function onBeforeRender(requestCycle, jdbcTemplate, factory, userModel) {
	}

**Markup HTML**

	<!DOCTYPE html>
	<html xmlns:wicket="http://wicket.apache.org">
	<head>
	  <meta charset="utf-8"/>
	</head>
	<body>
	<wicket:extend>
	  <form wicket:id="form">
	    <input type="password" wicket:id="passwordTextField"/>
	  </form>
	</wicket:extend>
	</body>
	</html>