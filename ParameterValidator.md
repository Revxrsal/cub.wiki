# ParameterValidator
ParameterValidator can be used to automatically validate any resolved parameters. This can add additional functionality based on custom annotations for example.

Let's say we have this simple annotation
```java
@Target(ElementType.PARAMETER)  
@Retention(RetentionPolicy.RUNTIME)  
public @interface Range {  
  
  int min() default Integer.MIN_VALUE;  
  
  int max() default Integer.MIN_VALUE;  
  
}
```

We want to use it to limit numerical numbers when needed.
```java
        commandHandler.registerParameterValidator(Number.class, (value, parameter, subject) -> {
            Range range = parameter.getAnnotation(Range.class);
            if (range == null) return;
            if (value.intValue() < range.min())
                throw new SimpleCommandException("&c" + parameter.getName() + " must be more than " + range.min());
            if (value.intValue() > range.max())
                throw new SimpleCommandException("&c" + parameter.getName() + " must be less than " + range.max());
        });        
```

Then we can use our amazing annotation right away:
```java
@Command("health")  
public void setHealth(Player sender, @Range(min = 0, max = 20) int health) {  
  sender.setHealth(health);  
}
```
