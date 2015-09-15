# Unit Tests #
OCTest - 

provides a basic set of assertions, such as:

* XCTAssertTrue
* XCTAssertFalse
* XCTAssertNotNil
* XCTAssertEqual
* XCTAssertEqualWithAccuracy
* XCTAssertEqualObjects
* etc.

built into XCode

http://stackoverflow.com/questions/33207/what-is-the-best-way-to-unit-test-objective-c-code

OCMock - 

provides the ability to mock, stub and verify interactions with dependencies

Mocking allows you to quickly spin up dependencies and make sure that the correctly interact with the unit (class) under test while stubbing out certain calls so that you can test logic branches that would otherwise be complicated to invoke.

http://ocmock.org/

# Acceptance Tests #
KIF - 

keep it functional

KIF has the advantage (or disadvantage) of being written in XCode so it is a little easier to interact with objects.

Calabash - 

testing framework written for cucumber

Calabash is written in Ruby and integrates well with cucumber. Some predefined steps have been written to help interact with the app under test. Touching, swiping, entering text, and waiting for stuff to be visible are some of the big ones.