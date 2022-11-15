# Overview
- Status: In Progress

The UPE Database API is intended to introduce the SQL Database offered by the OCF to various UPE projects. For the UPE website, this API will be used to get data for the new family tree.

# Context
## Goal

Experiment with integrating a database to a UPE project to avoid limitations with the Google Sheets API.

## Problem
1. **Google Sheets API limits the number of requests that can be made in a certain period of time.** If there are multiple people at trying to interact with a UPE project (e.g. SlackBot's Gacha Game) at the same time, there would be an error.
2. **Using a database reduces the number of random sheets that not too many people need access to.**
3. **We are not currently making use of a valuable resource that is free to us.**

## Out of Scope
1. Adding database support for every UPE project

# Design

## Database Design
[Relevant Information](https://www.ocf.berkeley.edu/docs/services/mysql/)

Engine: MySQL (MariaDB)

Max DB Size: 1 GB (requested by the OCF)

Table Size: 256 MB (general guideline)

### Schema

CREATE TABLE member (

  email TEXT PRIMARY KEY NOT NULL;

  name TEXT NOT NULL;

  position TEXT;

  committee TEXT;

);

### API Documentation

Swagger UI Documentation found at: /docs

ReDoc Documentation found at: /redoc

GET /members

GET /members/{memberId}

POST /members

DELETE /members

POST /members/search