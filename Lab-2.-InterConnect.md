#Lab-2. InterConnect

## InterConnect Lab Goals
* Understanding Concepts
  *  Net-SNMP, Flume, Kafka, Hypriot OS
* Connecting with each functions
  *  With Raspberry Pi and NUC
* Service Realization
  *  Operation Data Visibility

## 1. Concepts
* SNMP
  * Simple Network Management Protocol
  * Used in network management systems '''to monitor network-attached devices'''
  * Net-SNMP is a suite of software for using and deploying the SNMP protocol

* Flume
  * Log aggregator
    * Manay customizable data sources
    * Flume can be used to handle them and run asynchronously
  * Flume Agent
    * Source : Consuming events having a specific format and delivering it to the channel
    * Channel : Holding the event until that consumed
    * Sink : Removing an event from the channel and Putting it into an external repository or another source

* Kafka
  * Kafka 
    * a **distribute, partitioned, replicated** commit log service
    * It provides the functionality of a messaging system, but with a unique design
  * Basic messaging terminology
    * Topics : maintains feeds of messages in categories
    * Producers : processes that publish messages to a Kafka topic
    * Consumers : processes that subscribe to topics and process the feed of published messages
    * Broker : run as a cluster comprised of one or more servers





