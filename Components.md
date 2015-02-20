This is a list of library components.

## [Account](Accounts) 

## [Sections](Sections)

## Subheaders
A subheader is a divisor line with text that allows you to create groups inside the drawer

###### Add subheader method
```java
@Override
public void init(Bundle savedInstanceState) {
    this.addSubheader("Subheader title");
}
```

## Separators
A separator (or divisor) is a simple grey line used for diversify group of sections.

###### Add separator method
```java
@Override
public void init(Bundle savedInstanceState) {
    this.addDivisor();
}
```