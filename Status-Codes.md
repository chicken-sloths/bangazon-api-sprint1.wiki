
`200`: All's good!

`204`: Data does not exist in that location - but the location does exist.

`400`: `JSON` data sent did not meet the required parameters. Check the message for what parameters are necessary.

`404`: Nothing exists at that location, including the location itself. 
    
    /api/v1/bamboozled returns 404

`500`: Internal server error - something's wrong on our end