Welcome to the Perfkit_ELK_Publisher wiki!
# Perfkit_ELK_Publisher
At times, the need for an effective tool to evaluate the data plane performance of cloud environments becomes important. For example, you may want to compare and validate the performance of certain workloads on your cloud after an update. Here, we detail how we can leverage three open source tools to easily satisfy this need.
Official Download and Installation
==================================
  - Google PerfKit Benchmarker: A benchmarking tool geared towards data plane performance measuring. This is in contrast to Rally, a Benchmark-as-a-Service project for OpenStack, which is more for control plane performance at this time. Out-of-the box, PerfKit can run nearly 30 popular micro-benchmarks and workloads, and supports ten different cloud platforms including OpenStack.
   - https://github.com/GoogleCloudPlatform/PerfKitBenchmarker/
  - Elasticsearch: A search engine that stores and indexes JSON documents.
   - Elasticsearch: https://www.elastic.co/downloads/elasticsearch
  - Kibana: An interface plugin that provides visualization capabilities on top of the data indexed by Elasticsearch.
   - Kibana: https://www.elastic.co/downloads/kibana

My setup instruction:
=================
Quickly setup Elasticsearch and Kibana on Ubuntu 14.04. Run these commands:
  
    #The Offical recommanded java is Oracle JDK version 1.8.0_73 but OpenJDK maybe fine
    apt-get install openjdk-7-jre-headless
    wget -qO - https://packages.elastic.co/GPG-KEY-elasticsearch | sudo apt-key add -
    echo "deb http://packages.elastic.co/elasticsearch/2.x/debian stable main" | sudo tee -a /etc/apt/sources.list.d/elasticsearch-2.x.list
    apt-get update && sudo apt-get install elasticsearch
    update-rc.d elasticsearch defaults 95 10
    service elasticsearch start
Test:

    curl 'localhost:9200/'
    {
      "name" : "Arides",
      "cluster_name" : "elasticsearch",
      "version" : {
        "number" : "2.3.5",
        "build_hash" : "90f439ff60a3c0f497f91663701e64ccd01edbb4",
        "build_timestamp" : "2016-07-27T10:36:52Z",
        "build_snapshot" : false,
        "lucene_version" : "5.5.0"
      },
      "tagline" : "You Know, for Search"
    }



To setup Kibana 4.5.4, run these commands:
  
    #Requires Elasticsearch 2.3 or later:
    wget -qO - https://packages.elastic.co/GPG-KEY-elasticsearch | sudo apt-key add -
    echo "deb http://packages.elastic.co/kibana/4.5/debian stable main" | sudo tee -a /etc/apt/sources.list.d/kibana.list
    apt-get update
    apt-get install kibana
    sudo update-rc.d kibana defaults 95 10
    service kibana start

Test:

    Open http://localhost:5601 in browser
  
To Setup Perfkit with ELK publisher, download and follow READ_ME:
  
    git clone https://github.com/tedhtchang/PerfKitBenchmarker.git -b elasticsearch-publisher

Run Perfkit and publish your result to your Elasticsearch:
    
    #Run a cluster_boot benchmark on Openstack and publish to your elasticsearch on your localhost.
    pkb.py --cloud=OpenStack --benchmarks=cluster_boot --machine_type=m1.small --image=cirros  --openstack_image_username=cirros --openstack_network=provider --es_uri=http://localhost:9200