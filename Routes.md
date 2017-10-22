FRONT END
----------------------------------------
/{location}
/login
/signup
/user/user_id
/user_details_review_self/user_id
/biz/{restaurant}
/write_review/biz
/mail/{mail_id}
----------------------------------------

#API END POINTS
----------------------------------------
USER
  GET api/user - user information
  POST api/users - sign up

REVIEWS
  GET api/user_detail_review_self_id - list of user reviews
  POST api/write_review - create review
  PATCH api/write_review/id - edit review / different from update
  POST api/write_review/id - update review
  DELETE api/write_review/id - delete review

SEARCH RESULTS
  GET api/search - search results show page
  
