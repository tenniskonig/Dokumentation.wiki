## 1. Create Highscore
### 1.1 Brief Description
This Use-case allows users to view their penalties. The list is queried from the database, where games have negative points, as this represent the penalty.

## 2. Flow of Events

### 2.1 Basic Flow

UML Diagram:

![UML][]

[Narrative](https://github.com/Marv1104/Tenniskoenig/blob/master/src/test/resources/viewPenalties.feature):
```gherkin 
Feature: viewPenalties

  As a logged-in User
  I Want to view my penalties

  Scenario: view the penalties list
    Given I am on the hompepage
    When I click on element having id "penalties"
    Then I am on the penaltie page
    And element having id "penaltyListTable" should be present
```

### 2.2 Mock-Up

![MUP][]
 
## 3. Special Requirements
n/a

## 4. Preconditions
User has to be logged in, in order to view their penalties.
If the user has no penalties he will see an empty list.
 
## 5. Postconditions
n/a

## 6. Extension Points

You can find our SRS here: [Wiki-Home](https://github.com/tenniskonig/Dokumentation/wiki)

[UML]: https://github.com/tenniskonig/Dokumentation/blob/master/use-case_mockup/viewPenalty/UCPenalty.png "UML Diagram"
[MUP]: https://github.com/tenniskonig/Dokumentation/blob/master/use-case_mockup/viewPenalty/MUPPenalties.png "Mockup"