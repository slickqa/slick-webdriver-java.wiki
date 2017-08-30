# Examples
### Locate list of PageElements
    public class ExamplePage extends PageInFlow {
        protected PageElements inputElements = new PageElements(FindBy.tagName("input"));
        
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

    public class PageElementExampleTests extends BaseUITest {
        @Test
        public void findListOfPageElementsTest() {
            ExamplePage examplePage = new ExamplePage(browserWrapper);
            examplePage.listInputElements();
        }
    }

