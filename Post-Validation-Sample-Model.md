```
###Pure
Class meta::validation::test::Person
{
  firstName: String[1];
  lastName: String[1];
  age: Integer[1];
}

###Relational
Database meta::validation::test::TestDB
(
    Table PersonTable
    (
        ID          INT           PRIMARY KEY,
        FIRSTNAME   VARCHAR(200),
        LASTNAME    VARCHAR(200),
        AGE         INT
    )
)

###Mapping
Mapping meta::validation::test::PersonMapping
(
  meta::validation::test::Person: Relational
  {
    scope([meta::validation::test::TestDB])
    (
      firstName: PersonTable.FIRSTNAME,
      lastName: PersonTable.LASTNAME,
      age: PersonTable.AGE
    )
  }
)

###Connection
RelationalDatabaseConnection meta::validation::test::TestConnection
{
    store: meta::validation::test::TestDB;
    type: H2;
    specification: LocalH2
    {
        testDataSetupSqls: [
            'DROP TABLE IF EXISTS PersonTable;',
            'CREATE TABLE PersonTable (ID int, FIRSTNAME varchar(200), LASTNAME varchar(200), AGE int);',
            'INSERT INTO PersonTable VALUES (1, \'Name\', \'Name\', 24);',
            'INSERT INTO PersonTable VALUES (2, \'Name\', \'Name\', 32);',
            'INSERT INTO PersonTable VALUES (3, \'Name\', \'Name\', 31);',
            'INSERT INTO PersonTable VALUES (4, \'Name\', \'Name\', 17);',
            'INSERT INTO PersonTable VALUES (5, \'Name\', \'Name\', 34);',
            'INSERT INTO PersonTable VALUES (6, \'Name\', \'Name\', 12);',
            'INSERT INTO PersonTable VALUES (7, \'Name\', \'Name\', 34);',
            'INSERT INTO PersonTable VALUES (8, \'Name\', \'Name\', 56);',
            'INSERT INTO PersonTable VALUES (9, \'Name\', \'Name\', 32);',
            'INSERT INTO PersonTable VALUES (10, \'Name\', \'Name\', 23);'
        ];
    };
    auth: DefaultH2;
}

###Runtime
Runtime meta::validation::test::TestRuntime
{
    mappings: [meta::validation::test::PersonMapping];
    connections: [
        meta::validation::test::TestDB: [
            connection_1: meta::validation::test::TestConnection
        ]
    ];
}

###Service
Service meta::validation::test::DemoService
{
    pattern: '/validation/demoService';
    owners: ['xyz', 'abc'];
    documentation: 'Some helpful docs';
    autoActivateUpdates: true;
    execution: Single
    {
        query: |meta::validation::test::Person.all()->project([col(p|$p.firstName, 'firstName'), col(p|$p.lastName, 'lastName'), col(p|$p.age, 'age')]);
        mapping: meta::validation::test::PersonMapping;
        runtime: meta::validation::test::TestRuntime;
    }
    postValidations:
    [
        {
            description: 'A good description of the validation';
            params: [];
            assertions: [
                testAssert: tds: TabularDataSet[1]|$tds->filter(row|$row.getString('firstName')->startsWith('T'))->meta::legend::service::validation::assertTabularDataSetEmpty('Expected no first names to begin with the letter T'),
                testAssert2: tds: TabularDataSet[1]|$tds->groupBy([], agg('count', r:TDSRow[1]|$r, y|$y->count()))->filter(row|$row.getInteger('count') <= 10)->meta::legend::service::validation::assertTabularDataSetEmpty('Expected row count to be greater than 10');
            ];
        }
    ]
}

Service meta::validation::test::DemoServiceWithParams
{
    pattern: '/validation/demoServiceWithParams/{minAge}';
    owners: ['xyz', 'abc'];
    documentation: 'Some helpful docs';
    autoActivateUpdates: true;
    execution: Single
    {
        query: minAge: Integer[1]|meta::validation::test::Person.all()->project([col(p|$p.firstName, 'firstName'), col(p|$p.lastName, 'lastName'), col(p|$p.age, 'age')])->filter(row|$row.getInteger('age') >= $minAge);
        mapping: meta::validation::test::PersonMapping;
        runtime: meta::validation::test::TestRuntime;
    }
    postValidations:
    [
        {
            description: 'A good description of the validation';
            params: [18];
            assertions: [
                testAssert: tds: TabularDataSet[1]|$tds->filter(row|$row.getString('firstName')->startsWith('T'))->meta::legend::service::validation::assertTabularDataSetEmpty('Expected no first names to begin with the letter T'),
                testAssert2: tds: TabularDataSet[1]|$tds->groupBy([], agg('count', r:TDSRow[1]|$r, y|$y->count()))->filter(row|$row.getInteger('count') <= 10)->meta::legend::service::validation::assertTabularDataSetEmpty('Expected row count to be greater than 10');
            ];
        }
    ]
}

Service meta::validation::test::DemoServiceWithParamsMultiExecution
{
    pattern: '/validation/demoServiceWithParamsMultiExecution/{minAge}/{executionKey}';
    owners: ['xyz', 'abc'];
    documentation: 'Some helpful docs';
    autoActivateUpdates: true;
    execution: Multi
    {
        query: minAge: Integer[1]|meta::validation::test::Person.all()->project([col(p|$p.firstName, 'firstName'), col(p|$p.lastName, 'lastName'), col(p|$p.age, 'age')])->filter(row|$row.getInteger('age') >= $minAge);
        key: 'executionKey';
        executions['key1']: {
            mapping: meta::validation::test::PersonMapping;
            runtime: meta::validation::test::TestRuntime;
        }
        executions['key2']: {
            mapping: meta::validation::test::PersonMapping;
            runtime: meta::validation::test::TestRuntime;
        }
    }
    postValidations:
    [
        {
            description: 'A good description of the validation';
            params: [18, 'key1'];
            assertions: [
                testAssert: tds: TabularDataSet[1]|$tds->filter(row|$row.getString('firstName')->startsWith('T'))->meta::legend::service::validation::assertTabularDataSetEmpty('Expected no first names to begin with the letter T'),
                testAssert2: tds: TabularDataSet[1]|$tds->groupBy([], agg('count', r:TDSRow[1]|$r, y|$y->count()))->filter(row|$row.getInteger('count') <= 10)->meta::legend::service::validation::assertTabularDataSetEmpty('Expected row count to be greater than 10');
            ];
        }
    ]
}
```