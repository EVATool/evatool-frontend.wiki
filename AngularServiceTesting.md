# Testing Services in Angular

Testing rest calls is important but this should only be done in integration tests or when testing the UI as a whole.
The rest behavior should be mocked in unit tests. Angular provides a robust way of creating mocked instances of classes
and injecting them instead of the teal services.

There are different ways to achieve this. The best way (but not without drawbacks) is to manually create a mocked service
that extends the service you want to mock. This makes it possible to specifically mock behavior and use the mocked services
in all other tests to completely mock the rest behavior away.

## Mocking Rest Services

Let's say we have a RestService we want to test. This test is also used in other services and these services again are used in
multiple components. The way we mock the service will allow us to easily use the mocked version in all of our tests.

```
@Injectable({
  providedIn: 'root'
})
export class StakeholderRestService {

  constructor(
    private logger: LogService,
    private http: HttpClient) {
  }

  onInit(): void {

  }

  getStakeholders(): Observable<StakeholderDto[]> {
    this.logger.info(this, 'Get all Stakeholders');
    return this.http.get<StakeholderDto[]>(RestSettings.stakeholdersUrl);
  }
}
```

This RestService has a single method that returns a Observable of StakeholderDto's. The mocked version of the service looks like this:

```
@Injectable({
  providedIn: 'root'
})
export class MockedStakeholderRestService extends StakeholderRestService {
  constructor(
    logger: LogService,
    http: HttpClient,
    private sampleData: SampleDataService) {
    super(logger, http)
  }

  getStakeholders(): Observable<StakeholderDto[]> {
    return of(this.sampleData.dummyStakeholderDtos);
  }
}
```

We insert an additional SampleDataService in order to return data that mimicks the real data a rest call would have returned.
Now the rest service can be tested like this:

```
describe('StakeholderRestService', () => {
  let sampleData: SampleDataService;
  let httpMock: HttpTestingController;
  let service: StakeholderRestService;

  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [HttpClientTestingModule]
    });
    sampleData = TestBed.inject(SampleDataService);
    httpMock = TestBed.inject(HttpTestingController);
    service = TestBed.inject(StakeholderRestService);
  });

  afterEach(() => {
    httpMock.verify();
  });

  it('should be created', () => {
    expect(service).toBeTruthy();
  });

  it('should return all stakeholders>', () => {
    // Arrange
    const dummyDtos = sampleData.dummyStakeholderDtos;

    // Act
    service.getStakeholders().subscribe(stakeholders => {
      expect(stakeholders.length).toBe(dummyDtos.length);
      expect(stakeholders).toEqual(dummyDtos);
    });

    // Assert
    const req = httpMock.expectOne(RestSettings.stakeholdersUrl);
    expect(req.request.method).toBe('GET');
    req.flush(dummyDtos);
  });
});
```

The *httpMock* and *HttpClientTestingModule* are very important. They allow us to mock the http (or rest) behavior.
Note that the tests above do not use the *MockedStakeholderRestService* class. We only created this class in order to
mock away the behavior in services and componenets that use the *StakeholderRestService*. If a service uses the
*StakeholderRestService* it can be tested like shown in the next section.

## Inject the Mocked Rest Services in Data Services

As you can see, the *StakeholderDataService* uses the *StakeholderRestService* (it is injected in the constructor).

```
@Injectable({
  providedIn: 'root'
})
export class StakeholderDataService {
  @Output() loadedStakeholders: EventEmitter<Stakeholder[]> = new EventEmitter();

  stakeholders: Stakeholder[] = [];

  constructor(
    private logger: LogService,
    private stakeholderMapperService: StakeholderMapperService,
    private stakeholderRestService: StakeholderRestService) { }

  onInit(): void {
    // Load stakeholders.
    this.stakeholderRestService.getStakeholders().subscribe(stks => {
      let fromDtos: Stakeholder[] = [];
      stks.forEach(stk => {
        fromDtos.push(this.stakeholderMapperService.fromDto(stk));
      });
      this.stakeholders = fromDtos;
      this.logger.info(this, 'Stakeholders loaded');
      this.loadedStakeholders.emit(this.stakeholders);
    });
  }
}
```

The *StakeholderDataService* will be tested by using the mocker version of *StakeholderRestService*
Testing the functions of the *StakeholderDataService* looks like this.

```
describe('StakeholderDataService', () => {
  let sampleData: SampleDataService;
  let service: StakeholderDataService;

  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [HttpClientTestingModule],
      providers: [
        {
          provide: StakeholderRestService,
          useClass: MockedStakeholderRestService
        }]
    });

    sampleData = TestBed.inject(SampleDataService);
    service = TestBed.inject(StakeholderDataService);
  });

  it('should be created', () => {
    expect(service).toBeTruthy();
  });

  describe('#onInit', () => {
    it('should fire \'loadedStakeholders\' event', () => {
      // Arrange
      spyOn(service.loadedStakeholders, 'emit');

      // Act
      service.onInit();

      // Assert
      expect(service.loadedStakeholders.emit).toHaveBeenCalled();
    });

    it('should load stakeholders', () => {
      // Arrange

      // Act
      service.onInit();

      // Assert
      expect(service.stakeholders).toEqual(sampleData.dummyStakeholders);
    });
  })
});
```

We need to again import 

```
imports: [HttpClientTestingModule]
```

even though we do not use it. The *MockedStakeholderRestService* inherits from the real service and it is required for injection.
The most important part is the following when configuring the TestBed:

```
providers: [
{
    provide: StakeholderRestService,
    useClass: MockedStakeholderRestService
}]
```

This basically means: 'Whenever you see *StakeholderRestService*, use *MockedStakeholderRestService* instead!'

This way, we can comfortably use the mocked version of the service over the real one. All test testing *StakeholderDataService* above
will not depend on any rest calls or backend logic.

## Inject the Mocked Rest Services in all other Components

Every service/component that uses a rest service must contain the providers for that service poiting to the mocked version.
If you have multiple rest service that need to be mocked, it is recommended to use a static list of providers to easly
set them in the TestBed:

```
public static readonly providers: any[] = [
    {
        provide: DimensionRestService,
        useClass: MockedValueRestService
    },
    {
        provide: StakeholderRestService,
        useClass: MockedStakeholderRestService
    },
    {
        provide: AnalysisRestService,
        useClass: MockedAnalysisRestService
    },
    {
        provide: ImpactRestService,
        useClass: MockedImpactRestService
    }
]
```

In your component tests, use that static list like this:

```
providers:RestMockProviders.providers
```

Or like this if you have more component specific providers necessary for your tests:

```
providers: [NgScrollbar].concat(RestMockProviders.providers)
```


