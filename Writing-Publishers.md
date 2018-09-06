### Basics
Publishers are the part of ToughDay2 responsible for exposing the data in a particular format. They normally don't do any kind of processing, they only receive preprocessed or raw data and export it in a particular format. There are two out of the box publishers: the Console publisher and the CSV Publisher.

In Toughday2 there are two ways of publishing data:
* **Raw Publishing**: every test execution
* **Aggregated Publishing**: Preprocessed test execution data, based on Metrics and on a time slot controlled by the publish mode.
You will be able to implement in your `Publisher` any of the above ways of publishing data and activate/deactivate them at runtime.

### Creating a Publisher
Writing a new Publisher is as easy as writing a test. You just have to subclass the `Publisher` abstract class and implement the methods.

```java
import com.adobe.qe.toughday.api.core.MetricResult;
import com.adobe.qe.toughday.api.core.Publisher;
import com.adobe.qe.toughday.api.core.benchmark.TestResult;

import java.util.Collection;
import java.util.List;
import java.util.Map;

public class MyPublisher extends Publisher {
    private static final String RAW_FORMAT = "";

    @Override
    protected void doPublishAggregatedIntermediate(Map<String, List<MetricResult>> results) {
        doPublishAggregated(results);
    }
    
    
    @Override
    protected void doPublishAggregatedFinal(Map<String, List<MetricResult>> results) {
        doPublishAggregated(results);
    }
    
    private void doPublishAggregated(Map<String, List<MetricResult>> results) {
        for (String testName : results.keySet()) {
            List<MetricResult> testResultInfos = results.get(testName);
            for (MetricResult resultInfo : testResultInfos) {
                myExportAggregated(resultInfo.getName(),
                        resultInfo.getValue(),
                        resultInfo.getFormat(),
                        resultInfo.getUnitOfMeasure());
            }
        }
    }

    @Override
    protected void doPublishRaw(Collection<TestResult> testResults) {
        for (TestResult testResult : testResults) {
            Object data = testResult.getData();
            myExportRaw(String.format(RAW_FORMAT,
                    testResult.getTestFullName(),
                    testResult.getStatus().toString(),
                    testResult.getThreadId(),
                    testResult.getFormattedStartTimestamp(),
                    testResult.getFormattedEndTimestamp(),
                    testResult.getDuration(),
                    testResult.getData()));
        }
    }


    @Override
    public void finish() {
        // Clean up
        ...
    }
}
```
In the example above, we assumed `myExportRaw` and `myExportAggregated` methods as implementation details of publishers and kept the code as minimal as possible to exemplify how to access the different types of results.

The `doPublishRaw` method is for publishing raw data. For publishing aggregated data there are two methods, the `doPublishAggregatedIntermediate` which is going to be called during the entire execution and the `doPublishAggregated` method which is going to be called once at the end of execution.

The last method to be called is `finish` to allow your publisher to clean up.

Now you can add your publisher to a new execution from CLI using:
```bash
--add MyPublisher [ name=MyName aggregatedpublish=true/false rawpublish=true/false ] --add /path/to/my/extension
```
or from the YAML file using:
```yaml
...
extensions:
  - add : /path/to/my/extension

...
publishers:
  - add : MyPublisher
    properties:
      name: MyName
      aggregatedpublish: true/false
      rawpublish: true/false
...
```

The properties from the `[...]` are optional (both in the CLI and in the Yaml file) and you can add more properties to your publisher, just as you would to your test (see [link](Writing-Tests#configuration-parameters-properties)) 

**DSL Rules**:
* All Publishers must be public
* All Publishers must have a public constructor without any parameters

**Best Practices**:
* Never alter the results in a publisher. You can't know how many other publishers are before/after and they all receive the same result objects.
* If you require buffering, you'll have to implement it in your publisher. After the core passes the results to all the publishers, it discards them to not create memory leaks. This means that once your publishers receives a set of results, you won't be able to get them from the core at a later time