# sql-by-me
We'll cover some stuff related to sql !


# we'll start with ! our iitm bs dbms , basic sql ~ queries !

# grpa 3 

#right aproach 
SELECT t.team_id 
FROM teams t 
WHERE team_id NOT IN (
    SELECT team_id
    FROM players
    WHERE jersey_no IN (77,88)
    )

#wrong approach
SELECT p.team_id FROM players p
WHERE p.jersey_no NOT IN (77,88)

#cause !!!

we need those teams whose players does'nt wear jersey of no (77,88)

means :-

total_teams_set - teams_whose_players_wear_77,88_no_jersey = result

that's why !

#right aproach 
SELECT t.team_id 
FROM teams t 
WHERE team_id NOT IN (
    SELECT team_id
    FROM players
    WHERE jersey_no IN (77,88)
    )



# Grpa 2 

# There's no fucking max funtion for dob !

-so we gotta use this shit !

# right approach !
SELECT p.name FROM players p 
JOIN teams t 
ON  p.team_id = t.team_id 
WHERE t.name = 'Arawali'  
ORDER BY p.dob ASC 
LIMIT 1 


'ORDER BY p.dob ASC 
LIMIT 1 '

ASC cause ! the more smaller the dob ~ more older the person !

LIMIT 1 cause ! we need only 1 line , i mean only oldest person cause 2 line output is not the most oldest person cause 1 one is , you guys probably understood about what i'm trying to say !
