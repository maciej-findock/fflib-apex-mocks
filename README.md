# FinDock fork of FFLib ApexMocks

FinDock maintains this fork of [fflib-apex-mocks](https://github.com/apex-enterprise-patterns/fflib-apex-mocks) for PaymentHub and other FinDock packages.

## Branches

| Branch | Purpose |
| --- | --- |
| [`develop`](https://github.com/maciej-findock/fflib-apex-mocks/tree/develop) | Default branch for FinDock changes and selected upstream fixes. Start feature branches here and target this branch in pull requests. |
| [`master`](https://github.com/maciej-findock/fflib-apex-mocks/tree/master) | Upstream baseline. Update it only when synchronizing with upstream. It may lag behind upstream between updates. |

## Contributing

1. Check whether upstream already has a fix. If you bring one into `develop`, link the upstream pull request or commit and explain any adaptations.
2. Keep changes focused and avoid unrelated formatting so future upstream merges are easier to review.
3. Run the relevant tests and include the results in your pull request.
4. When updating a FinDock package that includes a copy of this library, link the corresponding change in this fork so maintainers can track both versions.

## Managed-package compatibility

Keep [`fflib_Mocks`](sfdx-source/apex-mocks/test/classes/fflib_Mocks.cls) and its metadata file on `develop` during upstream merges. PaymentHub retains this deprecated class as an empty stub to preserve its metadata identity in managed packages. Check the release and upgrade constraints of consuming packages before considering removal.

## Synchronizing with upstream

1. Fast-forward this fork’s `master` to [upstream `master`](https://github.com/apex-enterprise-patterns/fflib-apex-mocks/tree/master). If the branches have diverged, investigate before proceeding.
2. Open a pull request from this fork’s `master` into `develop`. Check for conflicts with FinDock customizations and fixes already brought over individually.
3. Review the diff and run the tests before merging. Validate the merged version in each consuming package before rolling it out.

---

# FFLib ApexMocks Framework

![Push Source and Run Apex Tests](https://github.com/apex-enterprise-patterns/fflib-apex-mocks/workflows/Create%20a%20Scratch%20Org,%20Push%20Source%20and%20Run%20Apex%20Tests/badge.svg)

ApexMocks is a mocking framework for the Salesforce Lightning Apex language. 

It derives its inspiration from the well known Java mocking framework [Mockito](https://site.mockito.org/)

<a href="https://githubsfdeploy.herokuapp.com?owner=apex-enterprise-patterns&repo=fflib-apex-mocks">
  <img alt="Deploy to Salesforce"
       src="https://raw.githubusercontent.com/afawcett/githubsfdeploy/master/src/main/webapp/resources/img/deploy.png">
</a>

## Using ApexMocks on the Salesforce Lightning Platform

ApexMocks allows you to write tests to both verify behavior and stub dependencies.

An assumption is made that you are using some form of [Dependency Injection](http://en.wikipedia.org/wiki/Dependency_injection) - for example passing dependencies via a constructor:
```Java
public MyClass(ClassA.IClassA dependencyA, ClassB.IClassB dependencyB)
```
This allows you to pass mock implementations of dependencies A and B when you want to unit test MyClass.

Lets assume we've written our own list interface fflib_MyList.IList that we want to either verify or stub:
```Java
public class fflib_MyList implements IList
{
    public interface IList
    {
        void add(String value);
        String get(Integer index);
        void clear();
        Boolean isEmpty();
    }
}
```
### verify() behaviour verification
```Java
// Given
fflib_ApexMocks mocks = new fflib_ApexMocks();
fflib_MyList.IList mockList = (fflib_MyList.IList)mocks.mock(fflib_MyList.class);

// When
mockList.add('bob');

// Then
((fflib_MyList.IList) mocks.verify(mockList)).add('bob');
((fflib_MyList.IList) mocks.verify(mockList, fflib_ApexMocks.NEVER)).clear();
```

If the method wasn't called the expected number of times, or with the expected arguments, verify will throw an exception.
The exception message contains details of the expected and actual invocations:

```
EXPECTED COUNT: 1
ACTUAL COUNT: 0
METHOD: EmailService__sfdc_ApexStub.sendTo(String)
---
ACTUAL ARGS: ("user-two@example.com")
---
EXPECTED ARGS: [[contains "user-one"]]

```

### when() dependency stubbing
```Java
fflib_ApexMocks mocks = new fflib_ApexMocks();
fflib_MyList.IList mockList = (fflib_MyList.IList)mocks.mock(fflib_MyList.class);

mocks.startStubbing();
mocks.when(mockList.get(0)).thenReturn('bob');
mocks.when(mockList.get(1)).thenReturn('fred');
mocks.stopStubbing();
```

## Utilties

### Setting a read-only field, such as a formula

```Java
Account acc = new Account();
Integer mockFormulaResult = 10;
acc = (Account)fflib_ApexMocksUtils.setReadOnlyFields(
        acc,
        Account.class,
        new Map<SObjectField, Object> {Account.Your_Formula_Field__c => mockFormulaResult}
);
System.assertEquals(mockFormulaResult, acc.Your_Formula_Field__c);
```

## Stub API
Using Salesforce's [Stub API](https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_testing_stub_api.htm), stub objects are generated dynamically at run time.
```Java
fflib_ApexMocks mocks = new fflib_ApexMocks();
fflib_MyList mockList = (fflib_MyList)mocks.mock(fflib_MyList.class);
```

## Documentation

* [ApexMocks Framework Tutorial](http://code4cloud.wordpress.com/2014/05/06/apexmocks-framework-tutorial/)
* [Simple Dependency Injection](http://code4cloud.wordpress.com/2014/05/09/simple-dependency-injection/)
* [ApexMocks Generator](http://code4cloud.wordpress.com/2014/05/15/using-apex-mocks-generator-to-create-mock-class-definitions/)
* [Behaviour Verification](http://code4cloud.wordpress.com/2014/05/15/writing-behaviour-verification-unit-tests/)
* [Stubbing Dependencies](http://code4cloud.wordpress.com/2014/05/15/stubbing-dependencies-in-a-unit-test/)
* [Supported Features](http://code4cloud.wordpress.com/2014/05/15/apexmocks-supported-features/)
* [New Improved apex-mocks-generator](http://code4cloud.wordpress.com/2014/06/27/new-improved-apex-mocks-generator/)
* [ApexMocks Improvements - exception stubbing, base classes and more](http://code4cloud.wordpress.com/2014/11/05/apexmocks-improvements-exception-stubbing-inner-interfaces-and-mock-base-classes/)
* [Matchers](http://superdupercode.blogspot.co.uk/2016/03/apex-mocks-matchers.html)
* [ApexMock blogs from Jesse Altman](http://jessealtman.com/tag/apexmocks/)
* [Order of calls verification](https://xonoxforce.wordpress.com/2017/03/26/inorder-verify/)
* [Answering](https://xonoxforce.wordpress.com/2017/03/31/answering-with-apex-mocks/)
* [Counters](https://xonoxforce.wordpress.com/2017/04/01/counters-in-apex-mocks-verifications/)
* [Troubleshooting](https://salesforce.stackexchange.com/questions/252460/my-apexmocks-arent-working-what-could-be-wrong)
