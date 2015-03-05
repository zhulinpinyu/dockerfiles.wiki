
REF:[Kibana 4 - Import and Export Visualizations and Dashboards with Elasticdump](http://air.ghost.io/kibana-4-export-and-import-visualizations-and-dashboards/)

###First Install [Elasticdump](https://github.com/taskrabbit/elasticsearch-dump)

(local)

    npm install elasticdump
    ./bin/elasticdump

(global)

    npm install elasticdump -g
    elasticdump
    
###Second Backup
eg. backup search,dashboard and visualization (kibana index is `.kibana`)

    elasticdump \
    --input=http://elasticsearch_host:9200/.kibana \
    --output=kibana-exported.json \
    --type=data \
    --searchBody='{"filter": { "or": [ {"type": {"value": "search"}}, {"type": {"value": "dashboard"}}, {"type" : {"value":"visualization"}}] }}'
    
###Third Restore

eg. restore in other elasticsearch_host (kibana index is `kibana-init` )
    
    elasticdump \
    --input=kibana-exported.json \
    --output=http://other_elasticsearch_host:9201/kibana-init \
    --type=data

###END

visit your new kibana view the result.
