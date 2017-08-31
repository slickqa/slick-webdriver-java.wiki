### JavaDoc: http://www.slickqa.com/slick-webdriver-java/

# Examples
### Locate list of PageElements
        // defining Page Elements
    PageElement inputElement = new PageElement("input elements", FindBy.tagName("input"));
        // getting a list of Page Elements
    ArrayList<PageElement> inputElementList = browserWrapper.getPageElements(inputElement);

### Locate single of PageElement
        // defining Page Elements
    PageElement inputQueryBox = new PageElement("Google Query Box", FindBy.name("q"));
    PageElement buttonGoogleSearch = new PageElement("Google Search Button", FindBy.value("Google Search"));
        // interacting with Page Elements
    browserWrapper.type(inputQueryBox, "searching for stuff");
    browserWrapper.click(buttonGoogleSearch);
   
### Locate a PageElement within another PageElement
    protected PageElement filesTable = new PageElement("Files table", FindBy.className("files"));
    protected PageElement inputElements = new PageElement("Examples Link", In.ParentElement(filesTable), FindBy.hrefContains("example"));

### Locate a PageElement within an iFrame that has and ID
    protected PageElement informationLink = new PageElement("FrameID", In.Frame("myDemoFrameID"), FindBy.name("myElement"));

### Locate a PageElement within an iFrame that does not have an ID
    protected PageElement demoIframe = new PageElement("Demo iFrame", FindBy.name("myDemoFrame"));
    protected PageElement forecastLink = new PageElement("Forecast Link", In.Frame(demoIframe), FindBy.attributeValue("data-qa", "forecast-link"));