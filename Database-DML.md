Database DDL

    use HouseRental;

    insert into PERSON (personID, firstName, lastName, email, phoneNumber, personType) values (1179, 'Maje', 'MacNeely', 'mmacneely2@surveymonkey.com', '583-411-3465', 'Seller');
    insert into PERSON (personID, firstName, lastName, email, phoneNumber, personType) values (1863, 'Meghan', 'Lufkin', 'mlufkin6@twitter.com', '919-517-9121', 'Seller');
    insert into PERSON (personID, firstName, lastName, email, phoneNumber, personType) values (2097, 'Currie', 'Aldwich', 'caldwich7@canalblog.com', '239-156-8766', 'Seller');    
    insert into PERSON (personID, firstName, lastName, email, phoneNumber, personType) values (1056, 'Merline', 'Unger', 'munger9@bigcartel.com', '278-110-6488', 'Seller');
    insert into PERSON (personID, firstName, lastName, email, phoneNumber, personType) values (1068, 'Pegeen', 'Dethloff', 'pdethloffa@etsy.com', '498-956-8455', 'Seller');
    insert into PERSON (personID, firstName, lastName, email, phoneNumber, personType) values (1028, 'Ricoriki', 'Hirsch', 'rhirschc@youku.com', '767-236-1354', 'Seller');
    insert into PERSON (personID, firstName, lastName, email, phoneNumber, personType) values (1111, 'Ryley', 'Cristofano', 'rcristofanod@icq.com', '284-955-2341', 'Seller');
    insert into PERSON (personID, firstName, lastName, email, phoneNumber, personType) values (2068, 'Northrup', 'Oby', 'nobye@archive.org', '620-495-9363', 'Seller');

    insert into PERSON (personID, firstName, lastName, email, phoneNumber, personType) values (1788, 'Newton', 'Vaudre', 'nvaudre0@sourceforge.net', '956-330-6368', 'Agent');
    insert into PERSON (personID, firstName, lastName, email, phoneNumber, personType) values (1415, 'Aldo', 'Fawcitt', 'afawcitt1@studiopress.com', '499-153-8551', 'Agent');
    insert into PERSON (personID, firstName, lastName, email, phoneNumber, personType) values (1407, 'Annora', 'Caccavella', 'acaccavellab@delicious.com', '568-881-7025', 'Agent');
    insert into PERSON (personID, firstName, lastName, email, phoneNumber, personType) values (1960, 'Jere', 'Brimson', 'jbrimson8@shop-pro.jp', '978-509-6299', 'Agent');
    insert into PERSON (personID, firstName, lastName, email, phoneNumber, personType) values (2003, 'Alyssa', 'Peete', 'apeete3@biblegateway.com', '480-111-8360', 'Agent');
    insert into PERSON (personID, firstName, lastName, email, phoneNumber, personType) values (1816, 'Latrena', 'Oxford', 'loxford4@cisco.com', '349-248-5780', 'Agent');

    insert into AGENT (personID, credentialNumber) values (1788, 'nga-685');
    insert into AGENT (personID, credentialNumber) values (1415, 'xml-557');
    insert into AGENT (personID, credentialNumber) values (1407, 'dvx-541');
    insert into AGENT (personID, credentialNumber) values (1960, 'kau-366');
    insert into AGENT (personID, credentialNumber) values (2003, 'jxx-389');
    insert into AGENT (personID, credentialNumber) values (1816, 'ykv-987');

    insert into PROPERTY (propertyID, personID, address, postalCode, city, province, numberOfBed, propertyType, description, dateListed, squareFeet, numbOfBathrooms, yearBuilt, style, price, propertyPurpose, agentID) values ('zqq-121', 1179, '10 Fremont Road', '7y3-n7h', 'Halifax', 'Nova Scotia', 2, 'Detached House', 'Function-based secondary knowledge base', '2018-11-09', 982, 3, 2008, 'Recreational', '$3739.45', 'Sell', 1788);
    insert into PROPERTY (propertyID, personID, address, postalCode, city, province, numberOfBed, propertyType, description, dateListed, squareFeet, numbOfBathrooms, yearBuilt, style, price, propertyPurpose, agentID) values ('aaz-726', 1863, '85 Carey Street', '6q8-w2i', 'Edmonton', 'Alberta', 4, 'Apartment', 'Multi-layered systemic product', '2018-12-08', 2863, 3, 2006, 'Recreational', '$2077.30', 'Rent', 1415);
    insert into PROPERTY (propertyID, personID, address, postalCode, city, province, numberOfBed, propertyType, description, dateListed, squareFeet, numbOfBathrooms, yearBuilt, style, price, propertyPurpose, agentID) values ('vcq-977', 2097, '95 Moose Road', '4y8-w8c', 'Calgary', 'British Columbia', 3, 'Detached House', 'Front-line transitional system engine', '2019-05-06', 2306, 2, 2007, 'Penthouse', '$7455.81', 'Rent', 1407);
    insert into PROPERTY (propertyID, personID, address, postalCode, city, province, numberOfBed, propertyType, description, dateListed, squareFeet, numbOfBathrooms, yearBuilt, style, price, propertyPurpose, agentID) values ('rsc-993', 1056, '1419 Walton Terrace', '0v7-w6t', 'Calgary', 'Manitoba', 4, 'Apartment', 'Re-engineered heuristic alliance', '2019-07-01', 2971, 2, 2007, 'Recreational', '$5935.78', 'Rent', 1960);
    insert into PROPERTY (propertyID, personID, address, postalCode, city, province, numberOfBed, propertyType, description, dateListed, squareFeet, numbOfBathrooms, yearBuilt, style, price, propertyPurpose, agentID) values ('rbc-049', 1068, '4053 Shopko Park', '7j4-r4e', 'Calgary', 'Ontario', 4, 'Detached House', 'Robust value-added system engine', '2019-05-18', 1110, 5, 2011, 'Single Level', '$4074.71', 'Sell', 2003);
    insert into PROPERTY (propertyID, personID, address, postalCode, city, province, numberOfBed, propertyType, description, dateListed, squareFeet, numbOfBathrooms, yearBuilt, style, price, propertyPurpose, agentID) values ('jyx-267', 1028, '70381 Charing Cross Center', '6x8-x3i', 'Calgary', 'Saskatchewan', 1, 'Condominium', 'Focused demand-driven ability', '2018-12-05', 2164, 3, 2002, 'Single Level', '$4545.41', 'Rent', 1816);
    insert into PROPERTY (propertyID, personID, address, postalCode, city, province, numberOfBed, propertyType, description, dateListed, squareFeet, numbOfBathrooms, yearBuilt, style, price, propertyPurpose, agentID) values ('jqe-366', 2068, '835 Eagle Crest Road', '1f1-g3j', 'Halifax', 'Saskatchewan', 4, 'Condominium', 'Open-architected fault-tolerant standardization', '2019-05-27', 715, 1, 2001, 'Penthouse', '$5505.91', 'Sell', 1788);

    insert into BUYER_TENANT (personID, budget) values (1179, '$7827.21');
    insert into BUYER_TENANT (personID, budget) values (1863, '$6432.78');
    insert into BUYER_TENANT (personID, budget) values (2097, '$5799.20');
    insert into BUYER_TENANT (personID, budget) values (1056, '$4848.84');
    insert into BUYER_TENANT (personID, budget) values (1068, '$1829.00');
    insert into BUYER_TENANT (personID, budget) values (1028, '$1229.62');
    insert into BUYER_TENANT (personID, budget) values (1111, '$6089.73');
    insert into BUYER_TENANT (personID, budget) values (2068, '$9730.45');

    insert into PICTURES (pictureID, pictureURL, propertyID) values (70, 'http://dummyimage.com/1474x1556.jpg/dddddd/000000', 'zqq-121');
    insert into PICTURES (pictureID, pictureURL, propertyID) values (60, 'http://dummyimage.com/1037x1348.jpg/ff4444/ffffff', 'aaz-726');
    insert into PICTURES (pictureID, pictureURL, propertyID) values (78, 'http://dummyimage.com/1519x1165.jpg/5fa2dd/ffffff', 'vcq-977');
    insert into PICTURES (pictureID, pictureURL, propertyID) values (68, 'http://dummyimage.com/1429x1455.jpg/5fa2dd/ffffff', 'rsc-993');
    insert into PICTURES (pictureID, pictureURL, propertyID) values (45, 'http://dummyimage.com/1088x1484.jpg/5fa2dd/ffffff', 'rbc-049');
    insert into PICTURES (pictureID, pictureURL, propertyID) values (98, 'http://dummyimage.com/1184x1517.jpg/cc0000/ffffff', 'jyx-267');
    insert into PICTURES (pictureID, pictureURL, propertyID) values (72, 'http://dummyimage.com/1492x1025.jpg/dddddd/000000', 'jqe-366');
