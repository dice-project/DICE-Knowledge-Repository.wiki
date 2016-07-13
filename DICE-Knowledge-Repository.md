# DICE IDE

| Items | Contents | 
| --- | --- | --- |
| **Short Description** | The DICE IDE is an integrated environment for MDE where a designer can create models to describe data-intensive applications and their underpinning technology stack. The IDE integrates the execution of the different DICE tools, in order to minimize learning curves and simplify adoption. It is based on Eclipse Neon 4.6 which is a de-facto standard for the creation of software engineering models based on the MDE approach. | 
| **Documentation** | <ul><li>D1.5 DICE framework - Initial version</li><li>D1.6 DICE framework - Final version http://www.dice-h2020.e/deliverables/</li></ul>|
| **Tutorial** | https://github.com/dice-project/DICE-Platform/blob/master/README.md    | 
| **Video**| Not available |
| **Source code** | https://github.com/dice-project/DICE-Platform |
| **Licence**|  Open source |
| **Contact**|Marc Gil (mgil[at]prodevelop.es) |

# DICE Tools 
## UML Profile 
| Items | Contents | 
| --- | --- | --- |
| **Short Description** | The DICE Profile is a UML Profile based on MARTE (Modeling and Analysis of Real-time and Embedded Systems) and DAM (Dependability Modeling and Analysis) profiles. The DICE Profile introduces concepts needed for the modeling of DIA at the different abstraction levels of DICE, i.e., DPIM, DTSM and DDSM.  | 
| **Documentation** | D2.1 - Design and quality abstractions - Initial version at http://www.dice-h2020.eu/deliverables/ |
| **Tutorial** | _Link to the QUDOS paper on the Profile when available_ | 
| **Video**| http://tiny.cc/z1qzay |
| **Source code** | https://github.com/dice-project/DICE-Profiles  |
| **Licence**| Open source  |
| **Contact**| José Merseguer (jmerse[at]unizar.es) |


## Delivery Tool 
| Items | Contents | 
| --- | --- | --- |
| **Short Description** | DICE delivery tools enable a simple way to continuously deploy data intensive applications in a testbed. Starting up Big Data clusters for running applications such as Storm is a matter of executing a TOSCA YAML document. The tools consist of a deployment service, which is complete with a web user interface and command line interface, and a DICE technology library. They can be used for experimenting with various setups of Big Data technology without the need to spend effort on manually installing and configuring the cluster. We have also designed the tools to work well in a Continuous Integration workflow, where they assist with the quality assurance of the data intensive applications being developed. | 
| **Documentation** | https://github.com/dice-project/DICE-Deployment-Service/blob/master/README.md  |
| **Tutorial** | https://github.com/dice-project/DICE-Deployment-Service/blob/master/doc/UserGuide.md | 
| **Video**| _Not Available_ |
| **Source code** | https://github.com/dice-project/DICE-Deployment-Service  |
| **Licence**| BSD 3-clause |
| **Contact**| Matej Artac (matej.artac[at]xlab.si) |

## Verification Tool 
| Items | Contents | 
| --- | --- | --- |
| **Short Description** | DICE Verification Tool allows designers to evaluate their design against user-defined properties, in particular safety ones, such as reachability of undesired configurations of the system which might be caused by the effect of node failures or by the incorrect design of timing constraints.
The verification process allows the DIA designer to perform verification tasks using a lightweight approach. DICE Verification Tool fosters an approach whereby formal verification is launched through interfaces that hide the complexity of the underlying models and engines. These interfaces allow the user to easily produce the formal model to be verified and the properties to be checked without the need of high technical expertise. | 
| **Documentation** | D3.5 - DICE verification tools - Initial version at http://www.dice-h2020.eu/deliverables/
The document provides an architectural and behavioural description of the tool, shows the model-to-model transformations required to translate a description of a DIA topology into a model which undergoes verification and a first relevant class of properties to verify. Finally, it provides an initial demonstrator of the tools which implements this translation.  |
| **Tutorial** | _Not Available_ | 
| **Video**| _Not Available_ |
| **Source code** | https://github.com/dice-project/DICE-Verification  |
| **Licence**| _Not Available_ |
| **Contact**| Matteo Rossi (matteo.rossi[at]politecnico.it) |

## Simulation Tool 
| Items | Contents | 
| --- | --- | --- |
| **Short Description** | The Simulation Tool is a key component of the DICE Framework. The tool is able to simulate the behavior of a DIA to assess its performance and reliability using a Petri net model. The DIA can be defined both at DPIM level or at DTSM level using a particular technology (e.g., Storm, Spark). The DIA needs to be modelled using the DICE profile. | 
| **Documentation** | D3.2 - DICE simulation tools - Initial version at http://www.dice-h2020.eu/deliverables/ |
| **Tutorial** | _Link to the JJCC paper on the Simulation Tool when available_ | 
| **Video**| http://tiny.cc/z1qzay |
| **Source code** | https://github.com/dice-project/DICE-Simulation  |
| **Licence**| Open Source  |
| **Contact**| José Merseguer (jmerse[at]unizar.es) |

## Optimization Tool 
| Items | Contents | 
| --- | --- | --- |
| **Short Description** | The optimization tool allows the DICE architect to assess the performance and minimize the deployment cost of data-intensive applications against user-defined properties, in particular meeting of deadlines under different levels of cluster congestion. The input is a DICE DDSM model, enriched with the SLAs to be achieved and a description of the execution environment (e.g., list of candidate providers, list of virtual machine types, etc.). The optimization consists in finding the less expensive cluster configuration able to guarantee the application jobs to be executed before a user defined deadline. The architect can analyze the application behavior under different conditions.  For example, she can study pros and cons of public clouds versus private cloud in terms of execution costs.  | 
| **Documentation** | D3.8.  DICE Optimization Tools — Initial Version |
| **Tutorial** | _Not Available_ | 
| **Video**| _Not Available_ |
| **Source code** | https://github.com/deib-polimi/diceH2020-space4cloudsWS
https://github.com/deib-polimi/diceH2020-space4cloud-webGUI |
| **Licence**| Apache 2  |
| **Contact**| Danilo Ardagna (danilo.ardagna@polimi.it)
Eugenio Gianniti (eugenio.gianniti@polimi.it) |

## Monitoring Tool 
| Items | Contents | 
| --- | --- | --- |
| **Short Description** | DICE monitoring platform (DMon) collects, stores, indexes and visualizes monitoring data in real-time from applications running on Big Data frameworks. It supports DevOps professionals with iterative quality enhancements of the source code and with the optimisation of the deployment environment. Leveraging on Elastic.co’s open source technology stack, DMon is a fully distributed, highly available and horizontally scalable platform. All the core components of the platform have been wrapped in microservices accessible through HTTP RESTful APIs for an easy control. DMon is able to monitor both the infrastructure (memory, CPU, disk, network etc.) and multiple Big Data frameworks, currently supported being Apache HDFS, YARN, Spark, Storm and MongoDB. The core components of the platform (Elasticsearch, Logstash, Kibana) and the node components running on the monitored cluster are easily controlled thanks to a Web-based user interface that backs up the DMon controller RESTful service. Visualization of collected data is fully customizable and can be structured in multiple dashboards based on your needs, or tailored to specific roles in your organization, such as administrator, quality assurance engineer or software architect. | 
| **Documentation** | https://github.com/dice-project/DICE-Monitoring/tree/master/src
and
http://wp.doc.ic.ac.uk/dice-h2020/wp-content/uploads/sites/75/2016/02/D4.1_Monitoring-and-data-warehousing-tools-Initial-version.pdf |
| **Tutorial** | _Not Available_ | 
| **Video**| 
https://drive.google.com/open?id=0B5xg7vkGTDqmTDY5Z25ubnhsTWM 
https://github.com/dice-project/DICE-Monitoring 
 |
| **Source code** | https://github.com/dice-project/DICE-Monitoring  |
| **Licence**| Apache 2  |
| **Contact**| Gabriel Iuhasz (iuhasz.gabriel[at]e-uvt.ro)  |

## Anomaly Detection Tool 
| Items | Contents | 
| --- | --- | --- |
| **Short Description** |  | 
| **Documentation** |  |
| **Tutorial** | _Not Available_ | 
| **Video**| _Not Available_ |
| **Source code** | _Not Available_ |
| **Licence**| _Not Available_  |
| **Contact**| |

## Trace Checking Tool 
| Items | Contents | 
| --- | --- | --- |
| **Short Description** |  | 
| **Documentation** |  |
| **Tutorial** | _Not Available_ | 
| **Video**| _Not Available_ |
| **Source code** | _Not Available_ |
| **Licence**| _Not Available_  |
| **Contact**| _Not Available_ |

## Enhancement Tool 
| Items | Contents | 
| --- | --- | --- |
| **Short Description** |  | 
| **Documentation** |  |
| **Tutorial** | _Not Available_ | 
| **Video**| _Not Available_ |
| **Source code** |  |
| **Licence**|   |
| **Contact**| |

## Quality Testing Tool 
| Items | Contents | 
| --- | --- | --- |
| **Short Description** |  | 
| **Documentation** | _Not Available_ |
| **Tutorial** | _Not Available_ | 
| **Video**| _Not Available_ |
| **Source code** | _Not Available_ |
| **Licence**| _Not Available_  |
| **Contact**| |

## Configuration Optimization Tool 
| Items | Contents | 
| --- | --- | --- |
| **Short Description** |  | 
| **Documentation** |  |
| **Tutorial** |  | 
| **Video**|  |
| **Source code** |  |
| **Licence**|   |
| **Contact**| |

## Fault Injection Tool 
| Items | Contents | 
| --- | --- | --- |
| **Short Description** |  | 
| **Documentation** |  |
| **Tutorial** | _Not Available_ | 
| **Video**| _Not Available_ |
| **Source code** |  |
| **Licence**|   |
| **Contact**| |
