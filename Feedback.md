**ER:**
- Editor of submitted document not identified

**A1:**
- Advanced search features not mentioned
- Project title not presented in headline
- Not all core features are described
- Not all topic features are described

**A2:**
- Generalization wrongly presented, arrow should only have the contour (not a black arrow)
- As authenticated user should be a generalization, other roles actores should been introduced
- No business rule for date validation

**A3:**
- Only Search page, not Search Results
- Only view profile page, no edit profile page
- No View Product Category page
- Navigation structure could be clearer

**EBD:**
- No EBD tag was defined
- Includes revision history section, but does not include any actual content

**A4:**
- No generalization is represented
- Roles are not entirely defined, no directionality is presented on associations
- Not all business rules are represented (e.g., limit the number of purchases, BR07?)
- Classes do not support all user stories (e.g., Preordering Games, US327?)
- Not null associations are not defined in diagram
- No 1-1 associations are defined
- Associations do not support all user stories (e.g., Preordering Games, US327?)

**A5:**
- Code executed without errors
- No justification for normal form is presented
- FKs not represented in N-Ns with the correct format in compact notation
- Use of NN and DF for FKs not correct in compact notation (e.g., user_id in order relation)
- No 1-1 associations are defined
- Generalization could be improved (e.g., why first name, last name, password, email, and username attributes are not in Users the table?)

**A6:**
- Code executed without errors
- Indexes are proposed to PKs (e.g., user_id, order_id, product_id)
- In FTS, field weighting is provided in the code, but not mentioned in the index text
- Amount of transactions could be further improved

**EAP:**
- Revision History not present or without meaningful data

**A7:**
- Granularity of modules could be further improved (e.g., Search Module, Static Pages Module, Individual Profile, etc.)
- M03 and M05 resources not specified in YAML
- Description of permission could be further improved

**A8:**
- Serious problems with routes (manual URL was required to access login page)
- Wrong credentials (required registration of user account)
- UI template requires deep attention, almost unusable (CSS problems?? Text is invisible...)
- No AJAX or API features are implemented
- No delete feature implemented
- Limited access to admin page

**A9:**
- Some routes not correctly implemented (e.g., search bar returns 403 error, Checkout cart returns 400 error, 500 error when navigating categories)
- Full text search cannot be tested (e.g., 403 Error)
- README.md was not updated
- Revision history section with changes to A2 and A7 not included
- HTML and CSS validation reports not provided
- Usability and Accessibility reports not provided
- Not all medium US were implemented
- Code comments could be improved