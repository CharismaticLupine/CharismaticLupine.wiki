Adding comment here to document our API interaction as I (Rob) understand it. 
    This will need to get moved to a more appropriate place later. 
    
  USER AUTHENTICATION PHASE:

    1. User opens app
       --> client side httpinjector detects presence of token (as in shortly-angular)
         a. if token present client sends GET request to 'users/signedin' 
            to check validity of token and set session. Current implementation tokens do not expire 
            but if user is not found it responds with a 401
         b. if not, client redirects to and renders a sign in page. (No API interaction has occured);

    2. User signs in 
       --> post request to 'users/signin' json object containing username and password
         a. if user is authenticated, response is JSON object containing {token: token}
         b. if not, throw error for either bad username or password

    3. User signs up
       --> post request to 'users/signup' json object containing username and password
         a. username already taken throws error
         b. otherwise, response is JSON object containting {token: token}

  PHYSICAL CHOOSING PHASE
    At this point, the mobile user is at the camera screen. They must take a photo to get any further.

    1. User takes a photo and chooses to send it to the server.
      --> GET request to 'physicals/X,Y' 
        Server runs 'getNearbyPhysicals' and returns an object with 0+ physicals
        On Client side:
          a. determines if its 0 or 1+
            i.  if 1+
              a. GET request to 'photos/byPhysical/:id' for each physical (id is the PHYSICAL id)
              b. render physical chooser screen
              c. record which physical user is adding to (one of which is 'new');
              c. GET request to 'comments/:id' (id is the PHYSICAL id) 
              d. render comment addition screen
            ii.  if 0
              a. record that user is creating new physical
              b. render comment addition screen
    
  PHYSICAL ADDITION PHASE

    1. User chooses to add additional photo / comment to the physical
      a. if NEW physical
      --> POST request to 'physical'  
          returns 'phsyicalId' to client
      b. in BOTH CASES
      --> POST request to 'photos' with body: {user: USERID, physical: PHYSICALID} ***NOT SURE HOW PHOTO DATA GETS ADDED***
      --> POST request to 'comments' with body: {user: USERID, physical: PHYSICALID, text: COMMENT}

    2. in both cases, clientApp redirects to a version of the comment addition screen with comment addition disabled.

