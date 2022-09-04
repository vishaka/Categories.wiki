Welcome to the Categories wiki!
<html>
<body>
<!--StartFragment--><div ccp_infra_version='3' ccp_infra_timestamp='1662329727500' ccp_infra_user_hash='1565411791' ccp_infra_copy_id='' data-ccp-timestamp='1662329727500'><html>

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">

</head>

<body link="#0563C1" vlink="#954F72">



S.No | Test Cases
-- | --
  | POST /category
1 | Verify that new category is created sucessfully when category name and id are valid for POST/category request
2 | Verify that /POST category api  throws an error if the request body format is not valid
3 | Verify that /POST category api  throws an error if the request body does not contain all the required parameter
4 | Verify that /POST category api throws an error if the request type is not json
5 | Verify that /POST category api throws an error if the server is down
  |  
  | GET /category
  |  
1 | Verify that get category api returns the category detaill if the valid values are provided for query parameters http://localhost:3030/categories?$limit=5&$skip=2
2 | verify that get category api returns all the categories if the query parameters are not provided
3 | Verify that the get catrgory response skips the category mentioned as value for skip parameter
4 | Verify that the get category throws an error if the limit parameter has any other value than interger
5 | Verify that the get category throws an error if the skip parameter has any other value than interger
  |  
  |  
  | PATCH /categories
  |  
1 | Verify that the category details are updated and PATCH request returns 200 response
2 | Verify that PATCH request  is not sent successfully if the required path parameter categoryid is blank
3 | Verify that PATCH request  is not sent successfully if the required new details are not  provided
4 | Verify that PATCH request throws an error if category id is not present on server
5 | Verify that PATCH request throws an error if category id is not integer
  |  
  | DELETE /categories
1 | Verify that category is deleted if all the valid details are provided in the request
2 | Verify that delete api return error if the category id mentioned is not present
3 | Verify that delete api return error if the category id mentioned is other than long
4 | Verify that delete api returns error if the category id is sent blank in request



</body>

</html>
</div><!--EndFragment-->
</body>
</html>