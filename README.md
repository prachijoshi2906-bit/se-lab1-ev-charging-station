Lab 1 - EV Charging Station Reservation System
Name:Prachi Ganesh Joshi      SRN:PES1UG24CS325      Sec:F
Overview

This repository contains the work completed for Lab 1: Requirements Engineering & UML Use-Case Modelling.

The problem considered in this lab is an EV Charging Station Reservation System under the theme Smart Cities, Transport & Logistics.

The system is intended for electric vehicle drivers who need to find suitable charging stations, check charger compatibility, reserve charging slots, and see the charging cost. Station operators can also keep charger and station information updated.

Problem Statement

EV drivers need a simple way to locate charging stations with the right connector type, check whether a charger is available, and reserve a charging slot in advance.

The system supports common EV connector types such as:

CCS

CHAdeMO

Type 2

A driver can choose an available 30-minute charging slot and see the applicable charging rate before confirming the reservation.

The system also handles cases where a driver reserves a slot but does not plug in. In this case, the reserved socket is released after 10 minutes and the applicable no-show penalty is applied.

Actors

The main actors considered in the system are:

EV Driver

The EV Driver searches for charging stations, checks compatible chargers, selects an available slot, views the charging cost, and makes a reservation.

Station Operator

The Station Operator manages station information such as charger availability, connector type, and charging rate.

Payment Gateway

The Payment Gateway is an external system used when the driver makes the payment for a reservation.

Main Use Cases

The use cases included in the UML diagram are:

Search Stations - Allows the driver to find available charging stations.

Check Compatibility - Checks whether a charger matches the driver's vehicle connector.

Reserve Slot - Allows the driver to reserve an available 30-minute charging slot.

Check Cost - Shows the charging rate and estimated cost before the reservation is confirmed.

Make Payment - Handles payment for the selected reservation.

Update Station Details - Allows the station operator to update station and charger information.

No-Show Penalty - Handles the case where the driver does not plug in within the allowed time.

Use-Case Relationships

The UML diagram contains both required types of relationships:

<<include>> is used where another action is part of the normal reservation process. For example, reserving a slot includes checking charger compatibility, checking the cost, and making the payment.

<<extend>> is used for the no-show case because the penalty is only applied when the driver does not plug in within 10 minutes of the reserved slot starting.

Requirements

The requirements table contains:

5 Functional Requirements (FR-001 to FR-005)

2 Non-Functional Requirements (NFR-001 and NFR-002)

Each requirement includes its ID, type, description, priority, acceptance criteria, and rationale.

The requirements cover charger compatibility, station search, charging cost, no-show handling, station updates, and system performance/security.

Use-Case Flow

The use-case flow document focuses on Reserve Slot.

It includes:

Preconditions

Postconditions

Main Success Scenario

Alternate Flow for a driver who does not plug in within 10 minutes

Repository Files

Requirements_Table.xlsx

Contains the complete functional and non-functional requirements table for the system.

UML_Use_Case_Diagram.pdf

Contains the UML use-case diagram showing the actors, use cases, system boundary, <<include>> relationships, and <<extend>> relationship.

Use_Case_Flow.pdf

Contains the detailed use-case flow for the Reserve Slot use case, including the normal flow and no-show alternate flow.

Lab

Lab: Lab 1 - Requirements Engineering & UML Use-Case Modelling

Problem: Problem Statement #21 - EV Charging Station Reservation System

Domain: Smart Cities, Transport & Logistics
