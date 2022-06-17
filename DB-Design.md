## projects :
id : integer
title : string
contact_email : string

## configurations
id: integer
type : string (pt, jira ... etc. Validate based on possible values)
project_id : integer
key : string
value : string

## users
id : integer
email : string
uuid : string ( like password )
type : string ( admin or manager ) - Admin can add a project, managers can view the data.


