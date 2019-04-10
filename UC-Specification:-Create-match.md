## 1. Enter Match
### 1.1 Brief Description
This Use-case allows users to create a new match. A match is played by minimum two players, and there have to be a final score or the match time. Only one player should insert the match, for the other players it will show up automatically.

## 2. Flow of Events

### 2.1 Basic Flow

UML Diagram:

![UML][]

[Narrative](https://github.com/Marv1104/Tenniskoenig/blob/master/src/feature/createMatch.feature):
```gherkin
Feature: create Match

  As a logged-in User
  I want to enter a played match

  Scenario: open create match form
    Given I am logged in
    And I am on the homepage
    When I click on element having id "createMatch"
    Then I should be on the enterMatch page
    And option "my name" by text from dropdown having id "player1" should be selected

  Scenario: enter one vs one match against another child
    Given I am logged in
    And I am on the enterMatch page
    When I select "player2 name" option by text from dropdown having id "player2"
    And I uncheck checkbox having id "teamMatch"
    Then element having id "pointsPlayer1" should be present
    And element having id "pointsPlayer2" should be present

  Scenario: enter one vs one match against an adult
    Given I am logged in
    And I am on the enterMatch page
    When I select "Erwachsener" option by text from dropdown having id "player2"
    And I uncheck checkbox having id "teamMatch"
    Then element having id "timePlayed" should be present

  Scenario: enter team match
    Given I am logged in
    And I am on the enterMatch page
    When I check checkbox having id "teamMatch"
    Then element having id "Player3" should be present
    And element having id "Player4" should be present

  Scenario: succesfully submit entered match
    Given I am logged in
    And I am on the enterMatch page
    And I enterd valid data
    When I click on element having id "submit"
    Then I should see a succes message

  Scenario: failure on submit entered form
    Given I am logged in
    And I am on the enterMatch page
    And I entered invalid Data
    When I click on element having id "submit"
    Then I should see a failure message
```

### 2.2 Mock-Up

Match child vs. child

![MUP][]

Match child vs. adult

![MUPADULT][]

Match team vs. team

![MUPTEAM][]

## 3. Special Requirements
## 4. Preconditions
The main preconditions for this use case are:
   * The user is logged in
   * The user has an account on the Tenniskönig webpage and has the right to create a match
 
## 5. Postconditions
If a match has been added it must be added with the server.
## 6. Extension Points

You can find our SRS here: [Wiki-Home](https://github.com/Marv1104/Tenniskoenig/wiki)

[UML]: https://github.com/Marv1104/Tenniskoenig/blob/master/documentation/ActivityDiagram_CreateMatch.png "UML Diagram"
[MUP]: https://github.com/Marv1104/Tenniskoenig/blob/master/documentation/use-case_mockup/enter%20match/EnterMatch.png "Mockup"
[MUPADULT]: https://github.com/Marv1104/Tenniskoenig/blob/master/documentation/use-case_mockup/enter%20match/EnterMatchAdult.png "MUP"
[MUPTEAM]: https://github.com/Marv1104/Tenniskoenig/blob/master/documentation/use-case_mockup/enter%20match/EnterMatchDouble.png "MUP"