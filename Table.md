**Javascript**

	/*
	Page onInitialize
	*/
	function onInitialize(requestCycle, disk, jdbcTemplate, factory, userModel) { 
  
	  var tableColumns = factory.createMap();
	  tableColumns.put("pageId", String.class);
	  tableColumns.put("title", String.class);
	  tableColumns.put("description", String.class);
  
	  var queryColumns = factory.createMap();
	  queryColumns.put("pageId", "page.page_id");
	  queryColumns.put("title", "page.title");
	  queryColumns.put("description", "page.description");
  
	  var filterForm = factory.createTable("filterForm", tableColumns, queryColumns, 10);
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