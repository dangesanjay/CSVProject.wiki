Python script- CSV to Neo4J update

import requests
from requests.auth import HTTPBasicAuth
import json
import sys

neo4j_link='http://localhost:7474'
neo4j_user='neo4j'
neo4j_password='C0gnizant@1'
#file_name=sys.argv[1]
#label_name=sys.argv[2] 
#--------------------------------------
data_to_send={"query" : "LOAD CSV WITH HEADERS FROM \"file:///"+file_name+".csv\"AS row CREATE (n:"+label_name+") SET n=row","params" : { }}
print data_to_send
send_data_url=neo4j_link+'/db/data/cypher'
upload_data_response = requests.post(send_data_url, auth=HTTPBasicAuth(neo4j_user, neo4j_password), verify=False, data=data_to_send)
if upload_data_response.status_code == 200:
    print "File Uploaded Successfully"
else:
    print "Error during file Upload. Please check if the file is present and retry"
    
#--------------------------------------

