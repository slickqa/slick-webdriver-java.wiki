### JavaDoc: http://www.slickqa.com/slick-webdriver-java/

# Examples
### Locate list of PageElements
    public class ExamplePage extends PageInFlow {

        private WebDriverWrapper browserWrapper;
        private PageElements inputElements = new PageElements(FindBy.tagName("input"));

        public ExamplePage(WebDriverWrapper browserWrapper) {
            this.browserWrapper = browserWrapper;
        }
        
        public void listInputElements() {
            ArrayList<PageElement> inputElementList = browserWrapper.getPageElements(inputElements);
            for (int x=0; x<inputElementList.size(); x++) {
                PageElement element = inputElementList.get(x);
                System.out.println("Input element: " + x + " has the id attribute value: " + browserWrapper.getAttribute(element, "id"));
                if (browserWrapper.isVisible(element) & browserWrapper.isEnabled(element)) {
                    System.out.println("Clicking on input element: " + x);
                    browserWrapper.click(element);
                }
            }
        }
    }

    public class ExampleTests extends BaseUITest {
        @Test
        public void findListOfPageElementsTest() {
            ExamplePage examplePage = new ExamplePage(browserWrapper);
            examplePage.listInputElements();
        }
    }

### Locate single of PageElement
    public class ExamplePage2 {
        private WebDriverWrapper browserWrapper;
        public static PageElement inputQueryBox = new PageElement("Google Query Box", FindBy.name("q"));
        public static PageElement buttonGoogleSearch = new PageElement("Google Search Button", FindBy.value("Google Search"));

        public ExamplePage2(WebDriverWrapper browserWrapper) {
            this.browserWrapper = browserWrapper;
        }

        public void searchFor(String whatToSearchFor) {
            browserWrapper.type(inputQueryBox, whatToSearchFor);
            browserWrapper.click(buttonGoogleSearch);
        }
    }

    public class Example2Tests extends BaseUITest {

        @Test
        public void interactWithElementsOnPage() {
            ExamplePage2 examplePage2 = new ExamplePage2(browserWrapper);
            examplePage2.searchFor("Kittens");
        }
    }

### Locate a PageElement within another PageElement
protected PageElement inputElements = new PageElement("Examples Link", In.ParentElement(filesTable), FindBy.hrefContains("example"));
public class GitHubPage extends PageInFlow {

    protected PageElement filesTable = new PageElement("Files table", FindBy.className("files"));
    protected PageElement inputElements = new PageElement("Examples Link", In.ParentElement(filesTable), FindBy.hrefContains("example"));

### Locate a PageElement within an iFrame that has and ID
    protected PageElement informationLink = new PageElement("FrameID", In.Frame("myDemoFrameID"), FindBy.name("myElement"));

### Locate a PageElement within an iFrame that does not have an ID
    protected PageElement demoIframe = new PageElement("Demo iFrame", FindBy.name("myDemoFrame"));
    protected PageElement forecastLink = new PageElement("Forecast Link", In.Frame(demoIframe), FindBy.attributeValue("data-qa", "forecast-link"));