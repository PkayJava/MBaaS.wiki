**Javascript**

	/*
	Page onInitialize
	*/
	function onInitialize(requestCycle, disk, jdbcTemplate, factory, pageModel) {
	  var form = factory.createForm("form");
	  var file = factory.createFileUpload(form,"file");
	  var image = factory.createImage(form,"image");
	  var okay = factory.createButton(form,"okay");
	}

	function okay__on_submit(requestCycle, disk, jdbcTemplate, button, pageModel) {
	  var files = userModel.get("file");
	  var file = files.get(0);
	  var fileId = disk.writeFile(file);
	  userModel['image'] = disk.httpFile(fileId);
	}

	/*
	Page onBeforeRender
	*/
	function onBeforeRender(requestCycle, disk, jdbcTemplate, factory, userModel) {
	  var image = factory.getChildren('image');
	  if (userModel['image'] == null || "".equals(image)){
	    image.setVisible(false);
	  } else {
	    image.setVisible(true);
	  }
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
	    <input type="file" wicket:id="file"/>
	    <br/>
	    <img wicket:id="image"/>
	    <button type="submit" wicket:id="okay">Okay</button>
	  </form>
	</wicket:extend>
	</body>
	</html>