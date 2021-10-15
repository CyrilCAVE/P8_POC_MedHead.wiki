# TDD FEATURES AND SCENARIOS
## HOSPITAL MANAGEMENT ##
***
Feature: **Create an hospital**
   * _In order to_ verify that BBH Booking Bed Hospital application work correctly
   _As_ a administrator user of application
   _I should be able to_ create an hospital with a minimum fo data

     Scenario: CreateHospital
 * _Given I_ open BBH.com
   _When I_ click on "creation an hospital" in menu list
   _Then I_ should get a page with field to fill
***

Feature: **Delete an hospital**
   * In order to verify that BBH Booking Bed Hospital application work correctly
   As a administrator user of application
   I should be able to delete an hospital with a minimum fo data (id or name)

     Scenario: DeleteHospital
* Given I open BBH.com
   When I click on "Deleted an hospital" in menu list
   Then I should get a page with field to indicate this hospital is deleted

***

## BED MANAGEMENT ##
***
Feature: **Add a Bed to  hospital**
   * In order to verify that BBH Booking Bed Hospital application work correctly
   As a administrator user of application
   I should be able to delete an hospital with a minimum fo data

   _Scenario:_ Addition
   * Given I open BBH.com
   When I click on "Deleted an hospital" in menu list
   Then I should get a page with the number of book available increase of one

***

Feature: **Subtraction a bed to the hospital**
   * In order to verify that BBH Booking Bed Hospital application work correctly
   As a administrator user of application
   I should be able to delete bed  to an hospital with a minimum fo data

   _Scenario:_ Subtraction
   * Given I open BBH.com
   When I click on "Deleted a bed to an hospital" in menu list
   Then I should get a page with the number of book available decrease of one

***
## BED BOOKING ##
***
Feature: **Book a Bed to  hospital**
   * In order to verify that BBH Booking Bed Hospital application work correctly
   As a user of application
   I should be able to book a bed in an hospital

   Scenario: BedBooking
   * Given I open BBH.com
   When I click on "Book an hospital" in menu list
   Then I should get a page with the number of book available decrease of one

***
Feature: **Unbook a Bed to  hospital**
   * In order to verify that BBH Booking Bed Hospital application work correctly
   As a user of application
   I should be able to unbooked an hospital

   Scenario: unbook
   * _Given I_ open BBH.com
   _When I_ click on "unbook an hospital" in menu list
   _Then I_ should get a page with the number of book available increase of one

***
Feature: **getting a list about hospital where a bed is available to book**
   * In order to verify that BBH Booking Bed Hospital application work correctly
   As a user of application
   I should be able to get a list of hospitals with free bed

   Scenario: BedHospitalList
   * _Given I_ open BBH.com
   _When I_ click on "unbook an hospital" in menu list
   _Then I_ should get a page with the Hospitals about some bed are available

***


Feature: **getting a list about to  hospital where the hospital is the rearest**
   * In order to verify that BBH Booking Bed Hospital application work correctly
   As a user of application
   I should be able to get a ordered list of hospitals with the nearest is displayed on the first line

   Scenario: get a ordered list
   * Given I open BBH.com
   When I click on "displayed" the list
   Then I should get a page with the Hospitals about some beds are available and the nearest in first

***





## Model 👍🏻 ##
Feature: Check addition in Google calculator
   In order to verify that google calculator work correctly
   As a user of google
   I should be able to get correct addition result

   Scenario: Addition
   * Given I open google.com
   When I enter 2+2 in search textbox
   Then I should get result as 4

***
