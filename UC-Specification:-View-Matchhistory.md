## 1. View Penalties
### 1.1 Brief Description
This Use-case allows the users to view their played games. They will see a list, with game they played and all information for the game. The list is queried from the database.

## 2. Flow of Events

### 2.1 Basic Flow

UML Diagram:

![UML][]

[Narrative](https://github.com/Marv1104/Tenniskoenig/blob/master/src/test/resources/viewMatchHistory.feature):
```gherkin 
Feature: viewMatchHistory

  As a logged-in User
  I Want to view all match i have played

  Scenario: view the penalties list
    Given I am on the hompepage
    When I click on element having id "matchHistory"
    Then I am on the matchHistory page
    And element having id "matchHistoryListTable" should be present
```

### 2.2 Mock-Up

![MUP][]
 
## 3. Special Requirements
n/a

## 4. Preconditions
User has to be logged in, in order to view their played games.
The user played games before.
 
## 5. Postconditions
n/a

## 6. Extension Points

You can find our SRS here: [Wiki-Home](https://github.com/tenniskonig/Dokumentation/wiki)

[UML]: https://github.com/tenniskonig/Dokumentation/blob/master/use-case_mockup/viewMatchHistory/UCMatchHistory.png "UML Diagram"
[MUP]: https://github.com/tenniskonig/Dokumentation/blob/master/use-case_mockup/viewMatchHistory/MUPMatchHistory.png "Mockup"