**Javascript**

	/*
	Page onInitialize
	*/
	function onInitialize(requestCycle, disk, jdbcTemplate, factory, pageModel) {
	  var form = factory.createForm("form");
	  var passwordTextField = factory.createPasswordTextField(form, "passwordTextField");
	}

	/*
	Page onBeforeRender
	*/
	function onBeforeRender(requestCycle, disk, jdbcTemplate, factory, pageModel) {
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