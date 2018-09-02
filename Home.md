## Overview
Recollect is built to provide a generic solution to an organization's needs regarding its data.  
Recollect provides the next capabilities implemented through the next subsystems...
Recollect is part of the reopen ecosystem and is optimized to route messages in to [root](http://github.com/linnovate/root) - the opensource operational platform.
![architecture](https://www.evernote.com/shard/s4/sh/90635de3-4926-40ad-a421-1d180ab627dd/1cb030333948697b/res/14a75542-9fa2-45b3-83f4-aa50783a538f/skitch.png?resizeSmall&width=832)

## Installation
Recollect is a cloud native application meaning it's built to be installed on public and private clouds - specifcially through docker-compose or helm on kubernetes.
### Docker Compose
- Install [docker-compose](https://docs.docker.com/compose/install/)
- run `docker-compose up -d `
### Helm
- Install [helm](https://docs.helm.sh/using_helm/)
- run `helm install recollect`

## Recollect Subsystems
- Collect   
*Services*
    * api
    * rabbitMQ
    * Elasticsearch
    
- Route
    * rules-ui (reroute)
    * rules-api
    * MongoDB
- Know
    * dashboard
    * Kibana

## Recollect Design
- [Rule Builder](https://www.figma.com/proto/KsfJlSu7dkuu0WYjM9Z6TqEs/dan-hotel?node-id=121%3A14984&scaling=scale-down-width)
- [Dashboard](https://www.figma.com/proto/KsfJlSu7dkuu0WYjM9Z6TqEs/dan-hotel?node-id=121%3A23216&scaling=scale-down-width)
- [Mobile](https://www.figma.com/proto/KsfJlSu7dkuu0WYjM9Z6TqEs/dan-hotel?node-id=211%3A16303&scaling=scale-down)


