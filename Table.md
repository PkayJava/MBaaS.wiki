**Javascript**

	/*
	Page onInitialize
	*/
	function onInitialize(requestCycle, disk, jdbcTemplate, factory, userModel) { 
	
	  var columns = [
	    {
	      "tableColumn":"pageId",
	      "queryColumn":"page.page_id",
	      "classColumn":String.class
	    },
	    {
	      "tableColumn":"title",
	      "queryColumn":"page.title",
	      "classColumn":String.class
	    },
	    {
	      "tableColumn":"description",
	      "queryColumn":"page.description",
	      "classColumn":String.class
	    }
	  ];

	  var filterForm = factory.createTable("filterForm", columns, 10);
	}

	function filterForm__from(jdbcTemplate){
	  return DSL.table("page");
	}

	/*
	Page onBeforeRender
	*/
	function onBeforeRender(requestCycle, disk, jdbcTemplate, factory, userModel) {
	}

**Markup HTML**

	<!DOCTYPE html>
	<html xmlns:wicket="http://wicket.apache.org">
	<head>
	  <meta charset="utf-8"/>
	</head>
	<body>
	<wicket:extend>
	  <form wicket:id="filterForm">
	    <table wicket:id="filterForm_table"/>
	  </form>
	</wicket:extend>
	</body>
	</html>