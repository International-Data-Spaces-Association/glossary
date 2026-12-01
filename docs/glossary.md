# IDSA Glossary

This glossary ensures consistent terminology across the documents of the International Data Spaces Association (IDSA).

The definitions are aligned with the following sources where possible:

- [ISO/IEC IS 20151-1](https://www.iso.org/standard/86589.html) Dataspace concepts and characteristics (under publication)
- [Dataspace Protocol (DSP), release 2025-1-err2](https://eclipse-dataspace-protocol-base.github.io/DataspaceProtocol/2025-1-err2/), ISO/IEC FDIS 26450
- [Decentralized Claims Protocol (DCP), version 1.0.1](https://eclipse-dataspace-dcp.github.io/decentralized-claims-protocol/v1.0.1/), ISO/IEC IS 26451

Terms taken from ISO/IEC IS 20151-1 are written in lower case, following ISO practice. Terms taken from the DSP and the DCP are capitalized, following those specifications. Where the sources use different terms for related concepts, the entries refer to each other.

IDSA writes "data space" as two words. The spelling "dataspace" is kept where it is part of a term or definition taken from a source, for example in "dataspace participant" or in the name Dataspace Protocol.

## A

### access policy

Definition to be added.

Note: A definition for this term is still to be agreed and will be added in a future release of this glossary.

See also: [Policy](#policy), [data policy](#data-policy), [usage policy](#usage-policy)

### Agreement

A concrete [Policy](#policy) associated with a specific [Dataset](#dataset) that has been agreed between the [Provider](#provider) and [Consumer](#consumer). It is a result of a [Contract Negotiation](#contract-negotiation) defining the [Policy](#policy) agreed to for a [Dataset](#dataset).

Note 1 to entry: The policies agreed upon typically include machine-processable [access](#access-policy) and [usage policies](#usage-policy).

See also: [data sharing contract](#data-sharing-contract)

(Source: [Dataspace Protocol 2025-1-err2, Terms and definitions](https://eclipse-dataspace-protocol-base.github.io/DataspaceProtocol/2025-1-err2/#terminology))

### assurance

grounds for justified confidence that a claim has been or will be achieved

(Source: [ISO/IEC IS 20151-1](https://www.iso.org/standard/86589.html), 3.11, originally from ISO/IEC/IEEE 15026-1:2019, 3.1.1)

## C

### Catalog

A collection of entries representing [Offers](#offer) that are advertised by a [Provider](#provider).

(Source: [Dataspace Protocol 2025-1-err2, Terms and definitions](https://eclipse-dataspace-protocol-base.github.io/DataspaceProtocol/2025-1-err2/#terminology))

### Catalog Protocol

A set of allowable [Message Types](#message-type) that are used to request a [Catalog](#catalog) from a [Catalog Service](#catalog-service).

(Source: [Dataspace Protocol 2025-1-err2, Terms and definitions](https://eclipse-dataspace-protocol-base.github.io/DataspaceProtocol/2025-1-err2/#terminology))

### Catalog Service

A [Participant Agent](#participant-agent) that makes a [Catalog](#catalog) available and accessible to [Participants](#participant).

(Source: [Dataspace Protocol 2025-1-err2, Terms and definitions](https://eclipse-dataspace-protocol-base.github.io/DataspaceProtocol/2025-1-err2/#terminology))

### Connector

Also referred to as Data Service

A [Participant Agent](#participant-agent) that performs [Contract Negotiation](#contract-negotiation) and [Transfer Process](#transfer-process) operations with other Connectors, by implementing [Dataspace Protocols](#dataspace-protocol). It produces [Agreements](#agreement) and manages [Dataset](#dataset) sharing.

(Source: [Dataspace Protocol 2025-1-err2, Terms and definitions](https://eclipse-dataspace-protocol-base.github.io/DataspaceProtocol/2025-1-err2/#terminology))

### Consumer

A [Participant](#participant) that requests access to an offered [Dataset](#dataset).

(Source: [Dataspace Protocol 2025-1-err2, Terms and definitions](https://eclipse-dataspace-protocol-base.github.io/DataspaceProtocol/2025-1-err2/#terminology))

### Contract Negotiation

A set of interactions between a [Provider](#provider) and [Consumer](#consumer) that establish an [Agreement](#agreement). It is an instantiation of the state machine of a [Contract Negotiation Protocol](#contract-negotiation-protocol). An outcome of a Contract Negotiation MAY be the production of an [Agreement](#agreement).

(Source: [Dataspace Protocol 2025-1-err2, Terms and definitions](https://eclipse-dataspace-protocol-base.github.io/DataspaceProtocol/2025-1-err2/#terminology))

### Contract Negotiation Protocol

A set of allowable [Message Type](#message-type) sequences defined as a state machine.

(Source: [Dataspace Protocol 2025-1-err2, Terms and definitions](https://eclipse-dataspace-protocol-base.github.io/DataspaceProtocol/2025-1-err2/#terminology))

## D

### data policy

human and machine-readable set of rights and obligations regarding access and use of data

See also: [Policy](#policy), [access policy](#access-policy), [usage policy](#usage-policy)

(Source: [ISO/IEC IS 20151-1](https://www.iso.org/standard/86589.html), 3.5)

### data sharing

&lt;dataspace&gt; (definition of data sharing in the context of data spaces) 

access to the same data by more than one authorized entity

Note 1 to entry: Use of the data can be synchronous or asynchronous.

Note 2 to entry: Data can be shared, for example, (i) by allowing access to, or the execution of operations over, the original dataset, or (ii) by giving a copy of the data to the interested entity.

Note 3 to entry: The way in which data is shared fundamentally influences the available controls and the statements needed in a data sharing agreement.

(Source: [ISO/IEC IS 20151-1](https://www.iso.org/standard/86589.html), 3.6, originally from ISO/IEC 23751:2022, 3.7, modified: "or processing of" removed)

### data sharing contract

formal and legally binding agreement between [dataspace participants](#dataspace-participant) containing policies, terms and conditions for [data sharing](#data-sharing)

Note 1 to entry: Data sharing contracts usually contain information about access to data, including its metadata, and data use.

Note 2 to entry: A data sharing contract is usually much more specific than a data sharing agreement which is often broader and often at an organizational level.

See also: [Agreement](#agreement)

(Source: [ISO/IEC IS 20151-1](https://www.iso.org/standard/86589.html), 3.7)

### data space

[environment](#environment) enabling trusted [data sharing](#data-sharing) between participating parties, based on an agreed [governance framework](#governance-framework), along with an agreed set of policies, semantic models, standardized protocols, processes, and facilitating services

IDSA note: ISO/IEC IS 20151-1 gives "dataspace" as the preferred term and "data space" as the admitted alternative term. IDSA deviates from this and uses "data space" as its preferred term.

(Source: [ISO/IEC IS 20151-1](https://www.iso.org/standard/86589.html), 3.1)

### Data Transfer Protocol

A set of rules and conventions that dictate how data is transmitted over a network by defining the format, error handling, and flow control. Examples include HTTP, FTP, MQTT, and AMQP.

(Source: [Dataspace Protocol 2025-1-err2, Terms and definitions](https://eclipse-dataspace-protocol-base.github.io/DataspaceProtocol/2025-1-err2/#terminology))

### data use

handling or dealing with data for a specific purpose

(Source: [ISO/IEC IS 20151-1](https://www.iso.org/standard/86589.html), 3.8, originally from ISO/IEC 5207:2024, 3.30, modified: Note 1 to entry removed)

### Dataset

Data or a technical service that can be shared by a [Participant](#participant).

(Source: [Dataspace Protocol 2025-1-err2, Terms and definitions](https://eclipse-dataspace-protocol-base.github.io/DataspaceProtocol/2025-1-err2/#terminology))

### dataspace governance authority role

Admitted alternative term: DSGA role

set of activities provided by one or more parties that establishes, governs, manages and enforces the technical policies and business rules of a [dataspace](#data-space)

(Source: [ISO/IEC IS 20151-1](https://www.iso.org/standard/86589.html), 3.4)

### dataspace participant

Admitted alternative term: participant

party that is acting in a [dataspace participant role](#dataspace-participant-role)

Note 1 to entry: By being accepted to be a participant in the dataspace, the party agrees to the governance arrangements and therefore the policies of the dataspace.

See also: [Participant](#participant)

(Source: [ISO/IEC IS 20151-1](https://www.iso.org/standard/86589.html), 3.2)

### dataspace participant role

Admitted alternative term: participant role

set of activities within a [dataspace](#data-space) for the purpose of [data sharing](#data-sharing) or related activities

Note 1 to entry: Related activities can include auditing or observing roles that do not include data sharing or governance activities.

(Source: [ISO/IEC IS 20151-1](https://www.iso.org/standard/86589.html), 3.3)

### Dataspace Protocol

A set of Messages and Message sequences that enables the interaction between [Participant Agents](#participant-agent) in a [Dataspace](#data-space). This may require additional concepts, which are not in the scope of the specification itself.

(Source: [Dataspace Protocol 2025-1-err2, Terms and definitions](https://eclipse-dataspace-protocol-base.github.io/DataspaceProtocol/2025-1-err2/#terminology))

### DID

A decentralized identifier as defined by [Decentralized Identifiers (DIDs) v1.0](https://www.w3.org/TR/did-core/).

(Source: [Decentralized Claims Protocol 1.0.1, Terminology](https://eclipse-dataspace-dcp.github.io/decentralized-claims-protocol/v1.0.1/#terminology))

## E

### environment

context determining the setting and circumstances of all influences upon a system

Note 1 to entry: The environment of an entity of interest includes external entities that can have various influences upon an entity, such as developmental, technological, business, operational, organizational, political, economic, legal, regulatory, ecological and social influences as well as external physical effects such as electromagnetic radiation, charged particles, gravitational effects, and electric and magnetic fields.

Note 2 to entry: A label attached as a qualifier to the term environment identifies a particular context within another context, such as development environment, test environment, and operational environment.

(Source: [ISO/IEC IS 20151-1](https://www.iso.org/standard/86589.html), 3.14, originally from ISO/IEC/IEEE 42010:2022, 3.13)

## G

### governance

human-based system comprising directing, overseeing and accountability

(Source: [ISO/IEC IS 20151-1](https://www.iso.org/standard/86589.html), 3.12, originally from ISO/IEC 38500:2024, 3.3)

### governance framework

strategies, policies, decision-making structures and accountabilities through which the organization's [governance](#governance) arrangements operate

(Source: [ISO/IEC IS 20151-1](https://www.iso.org/standard/86589.html), 3.13, originally from ISO/IEC TR 38502:2017, 3.1)

## H

### Holder

An entity that possesses a set of identity resources as defined by the [VC DataModel version of the selected profile](https://eclipse-dataspace-dcp.github.io/decentralized-claims-protocol/v1.0.1/#profiles-of-the-decentralized-claims-protocol). The holder will typically be the subject of a [Verifiable Credential](#verifiable-credential).

(Source: [Decentralized Claims Protocol 1.0.1, Terminology](https://eclipse-dataspace-dcp.github.io/decentralized-claims-protocol/v1.0.1/#terminology))

## I

### Issuer

An entity that asserts claims about one or more subjects by issuing a [Verifiable Credential](#verifiable-credential) to a [Holder](#holder).

(Source: [Decentralized Claims Protocol 1.0.1, Terminology](https://eclipse-dataspace-dcp.github.io/decentralized-claims-protocol/v1.0.1/#terminology))

## M

### Message Type

A definition of the structure of a Message.

(Source: [Dataspace Protocol 2025-1-err2, Terms and definitions](https://eclipse-dataspace-protocol-base.github.io/DataspaceProtocol/2025-1-err2/#terminology))

## O

### Offer

A concrete [Policy](#policy) associated with a specific [Dataset](#dataset).

(Source: [Dataspace Protocol 2025-1-err2, Terms and definitions](https://eclipse-dataspace-protocol-base.github.io/DataspaceProtocol/2025-1-err2/#terminology))

## P

### Participant

A member of one or more [Dataspaces](#data-space) that provides and/or consumes [Datasets](#dataset). It registers [Participant Agents](#participant-agent) that perform tasks on its behalf.

See also: [dataspace participant](#dataspace-participant)

(Source: [Dataspace Protocol 2025-1-err2, Terms and definitions](https://eclipse-dataspace-protocol-base.github.io/DataspaceProtocol/2025-1-err2/#terminology))

### Participant Agent

A technology system that performs operations and interactions in a [Dataspace](#data-space) on behalf of a [Participant](#participant), such as publishing a [Catalog](#catalog) or engaging in a [Transfer Process](#transfer-process). It is a logical construct and does not necessarily correspond to a single runtime process. While most interactions take place between so-called [Connectors](#connector), some interactions with other systems are required.

(Source: [Dataspace Protocol 2025-1-err2, Terms and definitions](https://eclipse-dataspace-protocol-base.github.io/DataspaceProtocol/2025-1-err2/#terminology))

### Policy

A set of rules, duties, and obligations that define the terms of use for a [Dataset](#dataset).

See also: [data policy](#data-policy), [access policy](#access-policy), [usage policy](#usage-policy)

(Source: [Dataspace Protocol 2025-1-err2, Terms and definitions](https://eclipse-dataspace-protocol-base.github.io/DataspaceProtocol/2025-1-err2/#terminology))

### Profile

A restriction or subset of a specification that enforces every occurrence of an externally defined class to be conformant with the original definition.

(Source: [Dataspace Protocol 2025-1-err2, Terms and definitions](https://eclipse-dataspace-protocol-base.github.io/DataspaceProtocol/2025-1-err2/#terminology))

### Provider

A [Participant](#participant) that offers a [Dataset](#dataset).

(Source: [Dataspace Protocol 2025-1-err2, Terms and definitions](https://eclipse-dataspace-protocol-base.github.io/DataspaceProtocol/2025-1-err2/#terminology))

## S

### Subject

The target of a set of claims contained in a [Verifiable Credential](#verifiable-credential) as defined by the [VC DataModel version of the selected profile](https://eclipse-dataspace-dcp.github.io/decentralized-claims-protocol/v1.0.1/#profiles-of-the-decentralized-claims-protocol). In a dataspace, a subject will be a [participant](#participant).

(Source: [Decentralized Claims Protocol 1.0.1, Terminology](https://eclipse-dataspace-dcp.github.io/decentralized-claims-protocol/v1.0.1/#terminology))

## T

### Transfer Process

A set of interactions between a [Provider](#provider) and [Consumer](#consumer) that give access to a [Dataset](#dataset) under the terms of an [Agreement](#agreement). It is an instantiation of the state machine of a [Transfer Process Protocol](#transfer-process-protocol).

(Source: [Dataspace Protocol 2025-1-err2, Terms and definitions](https://eclipse-dataspace-protocol-base.github.io/DataspaceProtocol/2025-1-err2/#terminology))

### Transfer Process Protocol

A set of allowable [Message Type](#message-type) sequences defined as a state machine.

(Source: [Dataspace Protocol 2025-1-err2, Terms and definitions](https://eclipse-dataspace-protocol-base.github.io/DataspaceProtocol/2025-1-err2/#terminology))

### trust

assumption that a product, service or entity will behave as expected for a given circumstance

(Source: [ISO/IEC IS 20151-1](https://www.iso.org/standard/86589.html), 3.9)

### trust anchor

well-defined, shared authority that creates [assurances](#assurance)

Note 1 to entry: The authority is shared in the sense that its services are used by multiple parties.

Note 2 to entry: The trust anchor can be relied on without the use of other parties.

(Source: [ISO/IEC IS 20151-1](https://www.iso.org/standard/86589.html), 3.10)

## U

### usage policy

Definition to be added.

Note: A definition for this term is still to be agreed and will be added in a future release of this glossary.

See also: [Policy](#policy), [data policy](#data-policy), [access policy](#access-policy)

## V

### Verifiable Credential

A tamper-evident credential whose authorship can be cryptographically verified as defined by the [VC DataModel version of the selected profile](https://eclipse-dataspace-dcp.github.io/decentralized-claims-protocol/v1.0.1/#profiles-of-the-decentralized-claims-protocol).

(Source: [Decentralized Claims Protocol 1.0.1, Terminology](https://eclipse-dataspace-dcp.github.io/decentralized-claims-protocol/v1.0.1/#terminology))

### Verifiable Data Registry

Maintains identifiers such as [DIDs](#did) and [Verifiable Credential](#verifiable-credential) schemas in a dataspace.

(Source: [Decentralized Claims Protocol 1.0.1, Terminology](https://eclipse-dataspace-dcp.github.io/decentralized-claims-protocol/v1.0.1/#terminology))

### Verifiable Presentation

A tamper-evident presentation of information whose authorship can be cryptographically verified as defined by [VC DataModel version of the selected profile](https://eclipse-dataspace-dcp.github.io/decentralized-claims-protocol/v1.0.1/#profiles-of-the-decentralized-claims-protocol).

(Source: [Decentralized Claims Protocol 1.0.1, Terminology](https://eclipse-dataspace-dcp.github.io/decentralized-claims-protocol/v1.0.1/#terminology))

### Verifier

An entity that receives a [Verifiable Credential](#verifiable-credential), optionally presented inside a [Verifiable Presentation](#verifiable-presentation) as defined by the [VC DataModel version of the selected profile](https://eclipse-dataspace-dcp.github.io/decentralized-claims-protocol/v1.0.1/#profiles-of-the-decentralized-claims-protocol).

(Source: [Decentralized Claims Protocol 1.0.1, Terminology](https://eclipse-dataspace-dcp.github.io/decentralized-claims-protocol/v1.0.1/#terminology))
