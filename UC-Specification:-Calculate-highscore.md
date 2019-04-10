## 1. Create Highscore
### 1.1 Brief Description
This Use-case allows users to get a high-score-list. The list is built with the data from the played matches.

## 2. Flow of Events

### 2.1 Basic Flow

UML Diagram:

![UML][]

[Narrative](https://github.com/tenniskonig/Dokumentation/blob/master/ActivityDiagram_CreateHighscore.png):
```gherkin 
Feature: calculateHighscore

  As a logged-in User
  I Want to view the highscore list

  Scenario: view the highscore list
    Given I am logged in
    And I am on the hompepage
    When I click on element having id "highscoreList"
    Then I am on the higscore page
    And element having id "highscoreListTable" should be present
```

### 2.2 Mock-Up

![MUP][]
 
## 3. Special Requirements
n/a

## 4. Preconditions
None, every visitor can view the Highscore. 
And if there is no mathch in the DB, the table will be empty
 
## 5. Postconditions
n/a

## 6. Extension Points

You can find our SRS here: [Wiki-Home](https://github.com/Marv1104/Tenniskoenig/wiki)

[UML]: https://github.com/Marv1104/Tenniskoenig/blob/master/documentation/ActivityDiagram_CreateHighscore.png "UML Diagram"
[MUP]: https://github.com/Marv1104/Tenniskoenig/blob/master/documentation/use-case_mockup/viewHighscores/Highscore.png "Mockup"