# Channel Manager OTA-XML API (v1.1)

## Introduction

Metglobal HDB XML API is a channel management two-way gateway for setting and distributing hotel rates, allotments, restrictions to sale channels and providing reservation information for integrated channel manager partners.

Hotels (can be a single hotel, a DMC, hotel groups or chains) using channel management interfaces can integrate their services to HDB XML API, to manage their products better, through using their PMS.
HDB XML API is based on sets of Open Travel Alliance (OTA) compliant messages that allows channel managers to easily push rates and availability to Metglobal's sale channels easily.

## Supported Functions:
    OTA_HotelAvailRQ - Used to retrieve combination of rooms and rate plans for a hotel.
    OTA_HotelAvailGetRQ - Used to fetch availability and restrictions
    OTA_HotelAvailNotifRQ - Used to update availability, Stop Sell, Min Stay, Max Stay, Closed To Arrival and Closed To Departure. 
    OTA_HotelRatePlanRQ - Used to fetch hotel's rate plans, rates, rooms with their allocation
    OTA_HotelRateAmountNotifRQ - Used to update rates
    OTA_HotelRatePlanNotifRQ - Only used for rate update (same as OTA_HotelRateAmountNotifRQ)
    OTA_HotelResNotifRQ - Used to push reservations, amendments and cancellations
    OTA_HotelGetMsgRQ - Used to fetch bookings by pulling them (paginated)

## Basic Principles:
Metglobal HDB XML API is based on SOAP principles. Each request must have a security header for authentication and a body which includes OTA message.

## Request URL:
http://api.met.ms/ota/ - Testing Environment 
https://api.metglobal.com/ota/ - Production Environment

## Content-Type:
Request Content-Type is text/xml

Metglobal provides single username (integer based) and password (hashed secure key) for each partner. This combination is being provided for all hotels.

## Inventory Unique Identifiers:
All inventory codes (hotel codes, room type codes, rate plan codes etc) are integer based unique identifiers because of performance considerations.

SOAP Message Structure
The Security Header structure conveys authentication information. It is mandatory and both the: 

    /wsse:UsernameToken/wsse:Username and /wsse:UsernameToken/wsse:Password 

elements are mandatory. 
The only acceptable value for the Password/@Type attribute is:
 
    <wsse:Password Type="http://docs.oasis-open.org/wss/2004/01/oasis-200401-wss-username-token-prof ile-
    1.0#PasswordText">SECRET</wsse:Password>

indicating a plain text password. Plain text password are acceptable as all communication is done over encrypted HTTP.
   
Partners will need to provide Metglobal with a single username and password to be used for Fetch Rooms and Inventory Push authentication. These credentials must be global for all hotels using the connection, not for each individual hotel. Partners should try to provide Metglobal with a singe URI endpoint for all messages.
Metglobal partners will be provided with a single username and password for reservation authentication, once the Fetch Rooms API has been completed.

    <SOAP-ENV:Envelope xmlns:SOAP-ENV="http://schemas.xmlsoap.org/soap/envelope/">
    <SOAP-ENV:Header xmlns:SOAP-ENV="http://schemas.xmlsoap.org/soap/envelope/"> <wsse:Security 
    soap:mustUnderstand="1" xmlns:wsse="http://docs.oasis-open.org/wss/2004/01
    /oasis-200401-wss-wssecurity-secext-1.0.xsd" xmlns:soap="http://schemas.xmlsoap.org/soap/enve lope/">
    <wsse:UsernameToken>
    <wsse:Username>USERNAME</wsse:Username>
    <wsse:Password Type="http://docs.oasis-open.org/wss/2004/01/oasis-200401-wss-username
    -token-profile-1.0#PasswordText">SECRET</wsse:Password>
          </wsse:UsernameToken>
        </wsse:Security>
       </SOAP-ENV:Header>
    <SOAP-ENV:Body xmlns:SOAP-ENV="http://schemas.xmlsoap.org/soap/envelope/"> <OTA_HotelAvailNotifRQ 
    xmlns="http://www.opentravel.org/OTA/2003/05" EchoToken="abc123" Ve
    rsion="1.0" TimeStamp="2005-08-01T09:30:47+08:00"> <AvailStatusMessages HotelCode="HOTEL">
    <AvailStatusMessage BookingLimit="10">
    <StatusApplicationControl Start="2010-01-01" End="2010-01-14" InvTypeCode="A1K" Rate
    PlanCode="GLD"/>
            </AvailStatusMessage>
          </AvailStatusMessages>
         </OTA_HotelAvailNotifRQ>
       </SOAP-ENV:Body>
     </SOAP-ENV:Envelope>

## Fetch Room and Rate Plan Combinations (OTA_HotelAvailRQ)
 
Metglobal will send a OTA_HotelAvailRQ to retrieve a list of available rooms and rates. The connected channel should return a list of room stays with all active room and rate combinations for the hotel.

 Sample Request
     <OTA_HotelAvailRQ xmlns="http://www.opentravel.org/OTA/2003/05"
    Version="1.0" TimeStamp="2016-08-21T19:35:14+0000"
    EchoToken="badf134134" AvailRatesOnly="true">
        <AvailRequestSegments>
             <AvailRequestSegment AvailReqType="Room">
                <HotelSearchCriteria>
                    <Criterion>
                         <HotelRef HotelCode="1" />
                    </Criterion>
                </HotelSearchCriteria>
            </AvailRequestSegment>
         </AvailRequestSegments>
    </OTA_HotelAvailRQ>

    ### Sample Response

    <OTA_HotelAvailRS xmlns="http://www.opentravel.org/OTA/2003/05"```
    Version="1.0" TimeStamp="2016-12-28T10:48:34+0300" EchoToken="fb57388d">```
        <Success /> 
        <RoomStays>
            <RoomStay>
               <RoomTypes>
                    <RoomType RoomTypeCode="128">
                        <RoomDescription Name="Standard Single Room" /> 
                    </RoomType> 
                </RoomTypes> 
                <RatePlans> 
                     <RatePlan RatePlanCode="173"> 
                         <RatePlanDescription Name="BB net refundable" /> 
                    </RatePlan> 
                </RatePlans> 
            </RoomStay> 
            <RoomStay> 
                <RoomTypes> 
                    <RoomType RoomTypeCode="127"> 
                        <RoomDescription Name="Standard Double Room" /> 
                    </RoomType> 
                </RoomTypes> 
                <RatePlans> 
                    <RatePlan RatePlanCode="173"> 
                        <RatePlanDescription Name="BB net refundable" />
                    </RatePlan> 
                </RatePlans> 
            </RoomStay> 
       <RoomStay> 
        <RoomTypes> 
            <RoomType RoomTypeCode="136"> 
                <RoomDescription Name="Economic Twin Room" /> 
            </RoomType> 
        </RoomTypes> 
        <RatePlans> 
            <RatePlan RatePlanCode="173"> 
                <RatePlanDescription Name="BB net refundable" /> 
            </RatePlan> 
        </RatePlans> 
    </RoomStay> 
    <RoomStay> 
        <RoomTypes> 
            <RoomType RoomTypeCode="135"> 
                <RoomDescription Name="Economic Triple Room" /> 
            </RoomType> 
        </RoomTypes> 
        <RatePlans> 
            <RatePlan RatePlanCode="173"> 
                <RatePlanDescription Name="BB net refundable" /> 
            </RatePlan> 
        </RatePlans> 
    </RoomStay> 
        </RoomStays> 
    </OTA_HotelAvailRS> 

## Get Availability and Restrictions (OTA_HotelAvailGetRQ):
It is possible to use OTA_HotelRatePlanRQ, OTA_HotelAvailGetRQ request to get rates, availability and restriction from Metglobal.

 Sample Request:

     <OTA_HotelAvailGetRQ EchoToken="AAAAAA" TimeStamp="2015-01-30T16:09:21"
    Target="Test" Version="2.000"
    xmlns="http://www.opentravel.org/OTA/2003/05">
        <POS>
            <Source>
                <RequestorID Type="22" ID="XXXXXXX" />
            </Source>
        </POS>
        <HotelAvailRequests>
            <HotelAvailRequest SendBookingLimit="1" BookingLimitMessageType="SetLimit">
                <DateRange Start="2016-10-06" End="2016-10-07" />
                <RatePlanCandidates>
                    <RatePlanCandidate RatePlanCode="116" />
                </RatePlanCandidates>
                <RoomTypeCandidates>
                    <RoomTypeCandidate RoomTypeCode="104" />
                </RoomTypeCandidates>
                <RestrictionStatusCandidates SendAllRestrictions="1">
                    <RestrictionStatusCandidate Status="Close" />
                    <RestrictionStatusCandidate Status="Open" />
                </RestrictionStatusCandidates>
                <LengthsOfStayCandidates SendLengthsOfStay="All" />
                <HotelRef HotelCode="11" />
            </HotelAvailRequest>
        </HotelAvailRequests>
    </OTA_HotelAvailGetRQ>
                                
### Sample Response
     <OTA_HotelAvailGetRS xmlns="http://www.opentravel.org/OTA/2003/05"
    Version="1.0" TimeStamp="2016-12-28T11:02:44+0300" EchoToken="AAAAAA">
        <Success />
        <AvailStatusMessages>
            <AvailStatusMessage BookingLimit="3">
                <StatusApplicationControl InvTypeCode="104" RatePlanCode="116" Start="2016-10-06" End="2016-10-06" />
                <RestrictionStatus Restriction="Arrival" Status="Open" />
                <RestrictionStatus Restriction="Departure" Status="Open" />
                <RestrictionStatus Restriction="Master" Status="Open" />
                <LengthOfStay>
                    <LengthOfStay Time="1" TimeUnit="Day" MinMaxMessageType="SetMinLos" />
                </LengthOfStay>
            </AvailStatusMessage>
            <AvailStatusMessage BookingLimit="0">
                <StatusApplicationControl InvTypeCode="104" RatePlanCode="116" Start="2016-10-07" End="2016-10-07" />
                <RestrictionStatus Restriction="Arrival" Status="Open" />
                <RestrictionStatus Restriction="Departure" Status="Open" />
                <RestrictionStatus Restriction="Master" Status="Open" />
                <LengthOfStay>
                    <LengthOfStay Time="1" TimeUnit="Day" MinMaxMessageType="SetMinLos" />
                </LengthOfStay>
            </AvailStatusMessage>
        </AvailStatusMessages>
    </OTA_HotelAvailGetRS>


## Availability & Restriction Update (OTA_HotelAvailNotifRQ): 
Supported availability & restrictions functionality:

* Room availability
* Stop sell or 'close out' of a room 
* Closed to arrival (CTA)
* Closed to departure (CTD)
* Minimum stays

All restriction updates will be sent through using the **RestrictionStatus** node:

### Available Restrictions

**Room is opened for sale

    <RestrictionStatus Status="Open" />
** Room is set as closed to arrival

    <RestrictionStatus Status="Close" Restriction="Arrival"/>

**Room is set as closed to departure**

    <RestrictionStatus Status="Close" Restriction="Departure" />

**Room is set as open to arrival**

    <RestrictionStatus Status="Open" Restriction="Arrival"/>

**Room is set as open to departure**

    <RestrictionStatus Status="Open" Restriction="Departure" />

**Room is stop sold**

    <RestrictionStatus Status="Close" />

 ### Sample Request

     <OTA_HotelAvailNotifRQ xmlns="http://www.opentravel.org/OTA/2003/05"
    Version="1.0" TimeStamp="2016-08-21T19:30:47+08:00" EchoToken="abc123">
        <AvailStatusMessages HotelCode="1">
            <AvailStatusMessage BookingLimit="5">
                <StatusApplicationControl Start="2017-01-01" End="2017-01-01" InvTypeCode="1" RatePlanCode="1" />
                <RestrictionStatus Status="Close" />
            </AvailStatusMessage>
            <AvailStatusMessage>
                <StatusApplicationControl Start="2017-01-01" End="2017-01-01" InvTypeCode="1" RatePlanCode="1" />
                <LengthsOfStay>
                    <LengthOfStay MinMaxMessageType="SetMinLOS" Time="4" />
                </LengthsOfStay>
            </AvailStatusMessage>
            <AvailStatusMessage>
                <StatusApplicationControl Start="2017-01-01" End="2017-01-01" InvTypeCode="1" RatePlanCode="1" />
                <RestrictionStatus Status="Close" Restriction="Arrival" />
            </AvailStatusMessage>
            <AvailStatusMessage>
                <StatusApplicationControl Start="2017-01-01" End="2017-01-01" InvTypeCode="1" RatePlanCode="1" />
                <RestrictionStatus Status="Close" Restriction="Departure" />
            </AvailStatusMessage>
        </AvailStatusMessages>
    </OTA_HotelAvailNotifRQ>
   
### Sample Response

     <OTA_HotelAvailNotifRS EchoToken="a41fa488-4c66-4449-82d0-0c716902f812"
    TimeStamp="2015-04-16T06:22:06.2018667- 04:00" Target="Test" Version="2.000"
     xmlns="http://www.opentravel.org/OTA/2003/05" TransactionIdentifier="111111">
     <Success />
    </OTA_HotelAvailNotifRS>

## Fetch Hotel's Rate Plans and Room Allocation (OTA_HotelRatePlanRQ)

Metglobal will be able to pull the available rate plans and room types from the demand partner system to update it in the setup for mapping. The same service is also used to retrieve rate for room type and rate plan service.

 ### Sample Request with All Rate Plans

     <OTA_HotelRatePlanRQ EchoToken="5f2c4c6b-642f-4d07-ad9c-02e5b5cdaa29"
    PrimaryLangID="en-us" Target="Test" TimeStamp="2014-12-19T16:09:15"
    Version="2.000" xmlns="http://www.opentravel.org/OTA/2003/05">
	<RatePlans>
	    <RatePlan>
		<HotelRef HotelCode="43" />
		    </RatePlan>
			</RatePlans>
		            </OTA_HotelRatePlanRQ>

 ### Sample Response
    <OTA_HotelRatePlanRS xmlns="http://www.opentravel.org/OTA/2003/05" Version="1.0" TimeStamp="2017-10-12T16:15:23+0300" EchoToken="5f2c4c6b-642f-4d07-ad9c-02e5b5cdaa29">
            <default:Success>true</default:Success>
            <default:RatePlans>
                <RatePlan RatePlanCode="211" CurrencyCode="EUR" RatePlanNotifType="New">
                    <Rates>
                        <Rate InvCode="Greatest Standard Twin Mountain View" InvTypeCode="111" BaseOccupancy="2" MinOccupancy="2" MaxOccupancy="3" ChildOccupancy="2"/>
                        <Rate InvCode="Standard Single Room Free Wifi" InvTypeCode="112" BaseOccupancy="1" MinOccupancy="1" MaxOccupancy="1" ChildOccupancy="0"/>
                        <Rate InvCode="Economic Triple Room" InvTypeCode="158" BaseOccupancy="2" MinOccupancy="1" MaxOccupancy="3" ChildOccupancy="2"/>
                    </Rates>
                    <Description Name="Short Description">
                        <Text>RO net refundable</Text>
                    </Description>
                </RatePlan>
                <RatePlan RatePlanCode="256" CurrencyCode="EUR" RatePlanNotifType="New">
                    <Rates>
                        <Rate InvCode="Greatest Standard Twin Mountain View" InvTypeCode="111" BaseOccupancy="2" MinOccupancy="2" MaxOccupancy="3" ChildOccupancy="2"/>
                        <Rate InvCode="Standard Single Room Free Wifi" InvTypeCode="112" BaseOccupancy="1" MinOccupancy="1" MaxOccupancy="1" ChildOccupancy="0"/>
                        <Rate InvCode="Economic Triple Room" InvTypeCode="158" BaseOccupancy="2" MinOccupancy="1" MaxOccupancy="3" ChildOccupancy="2"/>
                    </Rates>
                    <Description Name="Short Description">
                        <Text>BB SALE refundable</Text>
                    </Description>
                </RatePlan>
                <RatePlan RatePlanCode="269" CurrencyCode="EUR" RatePlanNotifType="New">
                    <Rates>
                        <Rate InvCode="Greatest Standard Twin Mountain View" InvTypeCode="111" BaseOccupancy="2" MinOccupancy="2" MaxOccupancy="3" ChildOccupancy="2"/>
                        <Rate InvCode="Standard Single Room Free Wifi" InvTypeCode="112" BaseOccupancy="1" MinOccupancy="1" MaxOccupancy="1" ChildOccupancy="0"/>
                        <Rate InvCode="Economic Triple Room" InvTypeCode="158" BaseOccupancy="2" MinOccupancy="1" MaxOccupancy="3" ChildOccupancy="2"/>
                    </Rates>
                    <Description Name="Short Description">
                        <Text>RO net refundable</Text>
                    </Description>
                </RatePlan>
            </default:RatePlans>
        </OTA_HotelRatePlanRS>

## Rate Update (OTA_HotelRateAmountNotifRQ)

Each OTA_HotelRateAmountNotifRQ message contains a single RateAmountMessages element which indicates the hotel to update using the RateAmountMessages/@HotelCode attribute. The RateAmountMessages/RateAmountMessage elements will contain the updates to process over a date range. There can be several RateAmountMessage updates per request, however each request will be limited to one hotel.

###  Sample Request for specific rate plans
     
    <OTA_HotelRatePlanRQ EchoToken="d8d8d05a-5789-4323-915d-1babeb1b9915"
    Target="Test" TimeStamp="2017-01-05T13:48:50" Version="2.000"
            xmlns="http://www.opentravel.org/OTA/2003/05">
            <RatePlans>
                <RatePlan>
                    <DateRange Start="2017-02-01" End="2017-03-03" />
                    <RatePlanCandidates>
                        <RatePlanCandidate RatePlanCode="211" />
                        <RatePlanCandidate RatePlanCode="256" />
                        <RatePlanCandidate RatePlanCode="269" />
                    </RatePlanCandidates>
                    <HotelRef ChainCode="" BrandCode="" HotelCode="43" />
                </RatePlan>
            </RatePlans>
        </OTA_HotelRatePlanRQ>

###  Sample Response:

    <OTA_HotelRatePlanRS
            xmlns="http://www.opentravel.org/OTA/2003/05" Version="1.0" TimeStamp="2017-10-12T14:56:04+0300" EchoToken="d8d8d05a-5789-4323-915d-1babeb1b9915">
            <default:Success>true</default:Success>
            <default:RatePlans>
                <RatePlan RatePlanCode="211" CurrencyCode="EUR" RatePlanNotifType="New">
                    <Rates>
                        <Rate InvCode="Economic Triple Room" InvTypeCode="158" Start="2017-12-01" End="2017-12-01">
                            <BaseByGuestAmts>
                                <BaseByGuestAmt AmountAfterTax="100" AmountBeforeTax="85.71" NumberOfGuests="2" AgeQualifyingCode="10"/>
                                <BaseByGuestAmt AmountAfterTax="0" AmountBeforeTax="-9.52" NumberOfGuests="3" AgeQualifyingCode="10"/>
                                <BaseByGuestAmt AmountAfterTax="90" AmountBeforeTax="76.19" NumberOfGuests="1" AgeQualifyingCode="8"/>
                                <BaseByGuestAmt AmountAfterTax="80" AmountBeforeTax="66.67" NumberOfGuests="2" AgeQualifyingCode="10"/>
                                <BaseByGuestAmt AmountAfterTax="70" AmountBeforeTax="57.14" NumberOfGuests="2" AgeQualifyingCode="10"/>
                                <BaseByGuestAmt AmountAfterTax="70" AmountBeforeTax="57.14" NumberOfGuests="1" AgeQualifyingCode="8"/>
                            </BaseByGuestAmts>
                            <AdditionalGuestAmounts>
                                <AdditionalGuestAmount AgeQualifyingCode="8" Amount="80"/>
                            </AdditionalGuestAmounts>
                        </Rate>
                    </Rates>
                    <Description Name="Short Description">
                        <Text>RO net refundable</Text>
                    </Description>
                </RatePlan>
                <RatePlan RatePlanCode="256" CurrencyCode="EUR" RatePlanNotifType="New">
                    <Rates>
                        <Rate InvCode="Economic Triple Room" InvTypeCode="158" Start="2017-12-01" End="2017-12-01"/>
                    </Rates>
                    <Description Name="Short Description">
                        <Text>BB SALE refundable</Text>
                    </Description>
                </RatePlan>
                <RatePlan RatePlanCode="269" CurrencyCode="EUR" RatePlanNotifType="New">
                    <Rates>
                        <Rate InvCode="Economic Triple Room" InvTypeCode="158" Start="2017-12-01" End="2017-12-01"/>
                    </Rates>
                    <Description Name="Short Description">
                        <Text>RO net refundable</Text>
                    </Description>
                </RatePlan>
            </default:RatePlans>
        </OTA_HotelRatePlanRS>

## Manage Rates (OTA_HotelRatePlanNotifRQ)

Metglobal will notify rates update/change to channels using OTA_HotelRatePlanNotifRQ and in turn receive response as success or error with OTA_HotelRatePlanNotifRS.

Room rate, child rate, single use rate (if applicable), extra adult, updates are supported. The rate is updated based on the currency as configured for the hotel in that channel.

Metglobal can update either amountaftertax or amountbeforetax however not both same time. Please note that tax info should have been pre-defined on Metglobal Compass before working on production environment for each hotel working with tax excluded rates.

 Successful Request

     <OTA_HotelRatePlanNotifRQ Version="2.000"
    EchoToken="5365e6d5-3a12-4579-bf7a-87b25c7a26fe" TimeStamp="2015-03-17T07:29:18" Target="Test" MessageContentCode="8"
    xmlns="http://www.opentravel.org/OTA/2003/05">
        <RatePlans HotelCode="5013">
            <RatePlan RatePlanCode="RP2" RatePlanNotifType="Delta">
                <Rates>
                    <Rate Start="2015-09-01" End="2015-09-05" CurrencyCode="USD" InvTypeCode="KSTN">
                        <BaseByGuestAmts>
                            <BaseByGuestAmt AgeQualifyingCode="10" AmountBeforeTax="123.00" />
                            <BaseByGuestAmt AgeQualifyingCode="8" AmountBeforeTax="61.50" />
                        </BaseByGuestAmts>
                    </Rate>
                 <Rate Start="2015-09-10" End="2015-09-10" CurrencyCode="USD" InvTypeCode="KSTN">
                        <BaseByGuestAmts>
                            <BaseByGuestAmt AgeQualifyingCode="10" AmountBeforeTax="123.00" />
                            <BaseByGuestAmt AgeQualifyingCode="8" AmountBeforeTax="61.50" />
                        </BaseByGuestAmts>
                    </Rate>
                </Rates>
            </RatePlan>
        </RatePlans>
    </OTA_HotelRatePlanNotifRQ>

### Sample Response

     <OTA_HotelRatePlanNotifRS xmlns="http://www.opentravel.org/OTA/2003/05"
    Version="1.0" TimeStamp="2005-08-01T09:30:47+08:00" EchoToken="abc123">
      <Success/>
    </OTA_HotelRatePlanNotifRS>

## Reservations (OTA_HotelResNotifRQ)

Metglobal HDB XML API is capable of two way integration and can push new reservations, modifications and cancellations on partner's endpoint based on OTA_HotelResNotifRQ message.

According to this standard, it is necessary to return receiver's booking id corresponding to the received reservation. ResStatus value will be "Commit" for new bookings, "Modify" for amended bookings, "Cancel" for cancelled bookings.

### Reservations Push Message:

    <?xml version="1.0" encoding="UTF-8"?>
    <SOAP-ENV:Envelope xmlns:SOAP-ENV="http://schemas.xmlsoap.org/soap/envelope/">
        <SOAP-ENV:Header>
            <wsse:Security xmlns:wsse="http://docs.oasis-open.org/wss/2004/01/oasis-200401-wss-wsse curity-secext 
    1.0.xsd" xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/" soap:mustUnderstand="1">
                <wsse:UsernameToken>
                    <wsse:Username>USERNAME</wsse:Username>
                    <wsse:Password Type="http://docs.oasis-open.org/wss/2004/01/oasis-200401-wss-username-t
    oken-profile-1.0#PasswordText">PASSWORD</wsse:Password>
                </wsse:UsernameToken>
            </wsse:Security>
        </SOAP-ENV:Header>
        <SOAP-ENV:Body>
            <OTA_HotelResNotifRQ xmlns="http://www.opentravel.org/OTA/2003/05" EchoToken="57c1c5651c1d1" 
    TimeStamp="2016-08-27T19:52:53Z" Version="1.0" ResStatus="Commit">
                <POS>
                    <Source>
                        <RequestorID ID="HLP" Type="22" />
                    </Source>
                </POS>
                <HotelReservations>
                    <HotelReservation CreateDateTime="2016-08-24T18:40:42Z">
                        <UniqueID Type="14" ID="AQWESTE4F9B452A" />
                        <RoomStays>
                             <RoomStay>
                                <RoomTypes>
                                    <RoomType RoomTypeCode="28" />
                                </RoomTypes>
                                <RatePlans>
                                    <RatePlan RatePlanCode="116">
                                        <RatePlanDescription>RO net non-refundable</RatePlanDescription>
                                        <Commission>
                                            <CommissionPayableAmount Amount="0.00" CurrencyCode="EUR" />
                                        </Commission>
                                    </RatePlan>
    </RatePlans>
                                   <RoomRates>
                                    <RoomRate RatePlanCode="116" RoomTypeCode="28" NumberOfUnits="1">
                                        <Rates>
                                            <Rate EffectiveDate="2016-08-26" ExpireDate="2016-08-27" UnitMultiplier="1" RateTimeUnit="Day">
                                                <Base AmountAfterTax="150.00" CurrencyCode="EUR" />
    </Rate>
                                            <Rate EffectiveDate="2016-08-27" ExpireDate="2016-08-28" 
    UnitMultiplier="1" RateTimeUnit="Day">
                                                <Base AmountAfterTax="150.00" CurrencyCode="EUR" /> Count="1" /> 
    Count="1" />
    End="2016-08-28" />
    CurrencyCode="EUR" />
    HotelName="otelotel" />
                </Rate>
            </Rates>
        </RoomRate>
    </RoomRates>
    <GuestCounts IsPerRoom="1">
        <GuestCount AgeQualifyingCode="10"
        <GuestCount AgeQualifyingCode="8"
    </GuestCounts>
    <TimeSpan Start="2016-08-26"
    <Total AmountAfterTax="150.00"
    <BasicPropertyInfo HotelCode="11"
    <GivenName>John</GivenName>
    <Profiles>
        <ProfileInfo>
            <Profile ProfileType="1">
                 <Customer>
                    <PersonName>
                        <Surname>Doe</Surname>
                    </PersonName>
                </Customer>
            </Profile>
        </ProfileInfo>
    </Profiles>
        </RoomStay>
    </RoomStays>
    <ResGuests>
        <ResGuest>
        </ResGuest>
    </ResGuests>
    <ResGlobalInfo>
        <Guarantee>
                                   <GuaranteesAccepted>
                                    <GuaranteeAccepted>
                                        <PaymentCard CardNumber="0000 0000 0000 0000" CardCode="MC" CardType="1"  
    ExpireDate="1118" SeriesCode="123">
                <CardHolderName>METGLOBAL DMCC</CardHolderName>
                </PaymentCard>
            </GuaranteeAccepted>
        </GuaranteesAccepted>
    </Guarantee>
    <Total AmountAfterTax="300.00"
    CurrencyCode="EUR" />
                        </ResGlobalInfo>
                     </HotelReservation>
                </HotelReservations> 
    </OTA_HotelResNotifRQ>
        </SOAP-ENV:Body>
    </SOAP-ENV:Envelope>

### Expected booking push response
 
    <OTA_HotelResNotifRS xmlns="http://www.opentravel.org/OTA/2003/05"
    Version="1.0" TimeStamp="2005-08-01T09:30:47+02:00"
    EchoToken="a879791878">
        <Success />
        <HotelReservations>
            <HotelReservation>
                <UniqueID Type="14" ID="3741" />
                    <ResGlobalInfo>
                        <HotelReservationIDs>
                        <HotelReservationID ResID_Type="14" ResID_Value="YourResConfirmationCode3741" />
                    </HotelReservationIDs>
                </ResGlobalInfo>
            </HotelReservation>
        </HotelReservations>
    </OTA_HotelResNotifRS>

## Pull method to fetch bookings (OTA_HotelGetMsgRQ)

This method is created to fetch bookings by pulling them. Response will be paginated.

### Sample Request:

     <OTA_HotelGetMsgRQ xmlns="http://www.opentravel.org/OTA/2003/05"
    Version="1.0" TimeStamp="2005-08-01T09:30:47+02:00" EchoToken="fb57388d">
     <Messages>
      <Message HotelCode="1" ReasonForRequest="Reservation Retrieval" StartSeqNmbr="1" EndSeqNmbr="10" />
     </Messages>
    </OTA_HotelGetMsgRQ>
                                                          
### Sample Response:

     <OTA_HotelGetMsgRS PrimaryLangID="en" TimeStamp="2015-06-17T12:50:04" ="4">
      <Success />
      <Messages>
        <Message>
          <MessageContent>
             <OTA_HotelResNotifRQ EchoToken="XXXX" TimeStamp="2015-06-17T12:40:04" ResStatus="Book">
                   // OTA_HotelResNotifRQ body content
            </OTA_HotelResNotifRQ>
          </MessageContent>
        </Message>
        <Message>
          <MessageContent>
            <OTA_HotelResNotifRQ EchoToken="XXXX TimeStamp="2015-06-17T12:45:04" ResStatus="Cancel" >
                  // OTA_HotelResNotifRQ body content
           </OTA_HotelResNotifRQ>
          </MessageContent>
        </Message>
      </Messages>
    </OTA_HotelGetMsgRS>

Please contact with cmsupport@metglobal.com for further information.