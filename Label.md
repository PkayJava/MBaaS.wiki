**Javascript**

	/*
	Page onInitialize
	*/
	function onInitialize(requestCycle, jdbcTemplate, factory, userModel) {
	  userModel.put("label", new Date());
	  var label = factory.createLabel("label");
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
	  <div wicket:id="label"></div>
	</wicket:extend>
	</body>
	</html>