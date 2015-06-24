##Welcome to the Neo4jPHP library for CodeIgniter wiki!

### Instructions

1. Copy the repository files to **application/libraries** folder in your project directory.

### Usage 
* call neo4j library like this: `$this->load->library('neo');`

### Set up the client
* open the neo library file and set the client in constructor

`$this->client = new Client('server-url', server-port);`  
`$this->client->getTransport()->setAuth('user', 'password');`

### Execute cypher
`$cypher = "match(n) return n limit 25";`  
`$this->neo->execute_query($cypher);`

### Functions
**add_index ($name)**  
 
**add_to_index ($index, $node, $property)**  
  
**get_node ($id)**  
parameters: $id | int   
returns:  node  

**add_node ($property, $value)**  
parameters: property | string, $value | value   
returns:  node  

**remove_node ($id)**  
parameters: $id | int   

**add_relation ($nodeId1, $nodeId2, $name, $data=array())**  
parameters: $nodeId1 | int, $nodeId2, $name | string, $data | array contains key value pairs   
returns:  node  

**get_relations ($nodeId)**  
parameters: $nodeId | int   
returns:  relations for a particular node  

**delete_relation ($id)**  
parameters: $id | int   

**add_label ($node_id, $name)**  
parameters: $node_id | int, $name | string value for label   

**remove_label ($node_id, $name)**  
parameters: $node_id | int, $name | string value for label   

**get_label_nodes ($label)**  
parameters: $label| string   
returns:  nodes for particular label  
 
**begin_transaction ()**  

**add_query_transaction ($qStr, $nodeId=array())**  

**commit_transaction ($transaction)**  

**rollback_transaction ($transaction)**  

**keep_alive_transaction ($transaction)**  

**transaction ($quries=array())**  

**execute_query ($query_str, $parameters=array())**  
parameters: $query_str | string, $parameters | optional array for passing parameters in query  
returns:  node   
**traverse ($relation, $depth=1)**  
parameters: $relation | string, $depth | int   
returns:  nodes   
**insert ($modelName, $data)**  
parameters: $id | int   
returns:  node id | int, $data | array key value pairs   
**update ($id, $data)**  
parameters: $id | int, $data | array key value pairs  
returns:  node Id | int   
**insert_with_index ($modelName, $property, $value)**  
parameters: $modelName | string value for label, $property | string, $value | value   
return: node Id | int