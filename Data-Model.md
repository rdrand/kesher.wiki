# Person
A person indicates a member, child, donor, relative, ancestor or anyone else. What the person is to the congregation is determined by their relationships, whether a death date is recorded and what kind of group they are part of. 
To keep things simple, people do not have contact information directly associated with them. Instead, the contact information for a group might be for a person in that group, and if required we can create options to copy some or all of a person's contact info if they change groups.

* id - each person is assigned an alphanumeric id. There are a few candidates. One is to use an assigned number, but as this id needs to match up in a mongo database and there's no referential integrity control, this seems less than idea. Email would work for modern people. For older or deceased people first-last-birthyear would likely work well (and could work for modern people as well). While rdms design avoids natural keys like this, for a small database, especially one that needs to be joined from external data, it seems ideal.
* first
* last
* middle
* hebrew
* groups an array of zero or more groups this person is associated with
* birthdate (gregorian, hebrew can be derived)
* deathdate (gregorian, hebrew can be derived)
* hebrew_yarhzeit (empty or true if deceased and converting to hebrew date)
* gender (m/f, other?)
* greeting (mr, miss, ms, mrs, dr) 

# Group
A group is one unit of people. A group can contain any number of people. People reference a group to express membership. Groups belong to a single type. Some uses will be small such as member households that may have between one and several associated people, and some groups will be large such as all the yahrzeits or all the donors. 

* id - an assigned unique numeric id that will never be reused.
* type integer
* addresses { the addresses type below embedded }
* phones { phone_number, type } - no more than one must be marked primary
* emails { email } - no more than one must be marked primary

# Address
* type - no more than one address must be labelled primary if there are any addresses
* label_name - a name used in sending postal mail to the group. Defaults to the first two people. If the first two people share the same last name it will default to firstname1 and firstname2 lastname. For other kinds of groups this would be the company name
* line1 - First line of the postal address
* line2 - Second line of the postal address
* city
* state
* zip

# Contact
* person_id
* time (date and time)
* subject (set of distinct topics, one word such as fundraising, dues, etc)
* notes