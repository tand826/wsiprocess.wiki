## ASAP
- https://github.com/computationalpathologygroup/ASAP

## SlideRunner
- https://github.com/DeepPathology/SlideRunner

## QuPath
- https://github.com/qupath/qupath
- Annotation data need to be exported as json file by custom groovy script like below.

```groovy
def annotations = getAnnotationObjects()
boolean prettyPrint = true
def gson = GsonTools.getInstance(prettyPrint)
new File("annotation.json").write(gson)
```