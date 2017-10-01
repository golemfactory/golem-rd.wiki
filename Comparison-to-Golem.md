# Comparison of other technologies to Golem

Considering that most of the briefly described technologies here have not been developed yet and they are on their way, it is quite difficult for us to compare Golem to those and say what other groups have and what the difference is or to predict what they will have in future. We of course observe similar technologies, let’s say our competitors, however, it is not politically correct to put words into sb's mouth without appropriate knowledge published by the authors. What is mentioned here is the material found on the websites and white papers as we assumed it as confirmed and declared information delivered by authors.

## iEx.ec

The goal of iEx.ec is to build a Blockchain-based fully distributed cloud infrastructure.

iEx.ec combines two technologies: Blockchain and Desktop Grid Computing. Blockchain allows to build decentralized marketplace for computing resources. The principle of Desktop Grid (called by iEx.ec a Volunteer Computing) is to collect the computing resources underutilized on the Internet to execute very large parallel applications at the fraction of the cost of a traditional supercomputer. 

All of those features are very similar to Golem.

The most specific for iEx.ec is that they declared to use their own platform called XtremWeb-HEP for sandboxing, data management, and security issues (in general). In case of Golem, we use docker environment for sandboxing as well as modified and adapted BitTorrent protocol for data management. Very specific for iEx.ec is that they use smart contracts of Ethereum to trigger larger off-chain algorithms and software. Golem works differently, where one of the nodes into a peer-to-peer network requests for computational power of the other nodes in the network. Smart contracts are not used to trigger algorithms.

## SONM

According to SONM itself, it is a "secure and cost-effective fog supercomputer, designed for general-purpose computing, from mobile app hosting to video rendering to DNA analysis. Miners all over the world can leverage their idle computer power to become part of the SONM network." This would mean that there are no significant difference to Golem. But, although we have tried really hard to comprehend their development process, it's really hard to tell where are they heading at the moment. For now it is safe to say that the main difference between Golem and SONM is the license (Golem: GPLv3, SONM: Apache Licence 2.0). They also announced that their main framework or a platform is so called Cocaine (Configurable Omnipotent Custom Applications Integrated Network Engine) https://tech.yandex.com/cocaine/. What we may find at Cocaine repository is that the framework is “For serious web developers only” or “If your startup idea is about processing terabytes of pirated video, we got data streaming and pipelining for you as well”. For sure, none of those is that what the Golem is. It should be mentioned that even we implement rendering, for Golem is the only first use-case, and it is for legal use. From our observation SONM develops for macOS and Linux only, in Golem we also include MS Windows.

## Gridcoin

Gridcoin is an open source cryptocurrency (GRC) which rewards volunteer computing performed upon the BOINC platform in a decentralized manner on top of proof of stake. BOINC is an open-source volunteer computing grid which combines the processing power of all individual users for the purposes of scientific research. BOINC has been developed for various technologies including CPUs, GPUs, PlayStations, smartphones and operation systems like MS Windows, macOS, Linux, and Android. It should be also noted that BOINC is a centralized third-party service that provides idle CPU processing power to various projects which likewise are centrally hosted. A combination of Gridcoin and BOINC was developed on MIT license to encourage computational power volunteers to support projects that make a major scientific contribution. The computational contribution is measured in Recent Average Credits, finally converted to GRC depending on individual contribution. 
In comparison, Golem was proposed to everybody who require computational power and everybody who may provide computational power (laptop computers, PCs, servers, clusters, grids, etc.) considering that there is a specific software implemented on Golem. Therefore, Golem would like to encourage software developers to implement their software on Golem. It means that in future the requestor will send the task to be calculated and will obtain the reliable result quickly and cheaply. It also means that from the user point of view it does not matter what technology is used for calculations that makes Golem technology agnostic. Finally, one of the main assumptions of Golem is to deliver the system that is completely decentralized.

## Elastic

According to Elastic itself, people (such as scientists) who are in need of large amounts of computation power do not have to rent an expensive, commercial cloud computing solution anymore. Instead, they can submit their tasks to the Elastic Network along with a certain amount of Elastic Coins. Other users can then offer their spare processing power to contribute to the calculation of those tasks and earn Elastic Coins in exchange. This is similar to the Bitcoin mining process, but without wasting the energy.

With Elastic a use case has to be coded by the user of the system in Elastic’s own programming language - Elastic PL. In comparison, in Golem a specific use case is implemented by software developers and then is available to the user making Golem technology agnostic.

From our understanding, Elastic makes it possible to use mining technology to do practical calculations instead of wasting the energy for common PoW like in the BitCoin protocol. However, such approach where calculations are replicated several times (not saying a lot) is very expensive and surely unprofitable because consumed electricity, despite high reliability and correctness of the result. In comparison, Golem would like specific own methods for verifying results as well as a reputation system to identify malicious users. It differs totally from Elastic technology.


## BitWrk

According to BitWrk it is a Bitcoin-fueled Peer-to-Peer Blender Rendering platform - a dedicated platform for Blender rendering. By dispatching the work to a swarm of computers on the Internet, BitWrk reduces the rendering times significantly. 
This is a client/server technology with a central service written in Go and based on Google AppEngine. It exports an API for entering bids and updating transactions. Every transaction's lifecycle can be traced, and all communication is secured with Elliptic-Curve cryptographic signatures. These are of the same kind than those that can be generated using the original Bitcoin client, so it is very easy to test for correctness.

In comparison, Golem is decentralized supercomputer where Blender is implemented as a first use-case. In future, Golem will bring the platform where software developers will be able to implement any software. BitWrk uses BitCoin to pay providers of computational power. Golem uses GNT. 

## Maidsafe

Maidsafe itself calls it ‘The World's First Autonomous Data Network’. According to Maidsafe, blockchain based storage solutions that store a data identifier (e.g. hash) in a blockchain, but store the data 'somewhere else' do not improve the security of our data. That 'somewhere else' still needs to be secured, and if this data can be deleted, or our access denied these 'solutions' are not fit for purpose. The SAFE Network removes people from the management of our information to protect the world's data. The SAFE network is autonomous and decentralised. Maidsafe is being developed on commercial license. In comparison, Golem has nothing with storing the data until it needs to be stored for further calculations. Golem focuses on providing computational power in peer-to-peer network to the requestors of computational power. Since calculations cannot be done without data Golem assumes using or adopting an open software technology for temporary storage or eventually develop its own technology.
