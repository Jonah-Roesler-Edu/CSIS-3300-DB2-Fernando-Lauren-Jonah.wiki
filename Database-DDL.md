create database HouseRental;

Use HouseRental;

create table PERSON (
	personID INT AUTO_INCREMENT,
	firstName VARCHAR(50),
	lastName VARCHAR(50),
	email VARCHAR(50),
	phoneNumber VARCHAR(50),
	personType VARCHAR(5),
 	PRIMARY KEY (personID)
);

create table PROPERTY (
	propertyID VARCHAR(50),
	personID INT,
	address VARCHAR(50),
	postalCode VARCHAR(50),
	city VARCHAR(9),
	province VARCHAR(16),
	numberOfBed INT,
	propertyType VARCHAR(14),
	description VARCHAR(50),
	dateListed DATE,
	squareFeet INT,
	numbOfBathrooms INT,
	yearBuilt VARCHAR(50),
	style VARCHAR(12),
	price VARCHAR(50),
	propertyPurpose VARCHAR(4),
	agentID INT,
PRIMARY KEY (propertyID)
);

create table BUYER_TENANT (
	personID INT,
	budget VARCHAR(50),
	PRIMARY KEY (personID)
);

create table AGENT (
	personID INT,
	credentialNumber VARCHAR(50),
	PRIMARY KEY (personID)
);

create table PICTURES (
	pictureID INT AUTO_INCREMENT,
	pictureURL VARCHAR(50),
	propertyID INT,
	PRIMARY KEY (pictureID)
);
