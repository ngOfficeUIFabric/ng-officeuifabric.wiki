This project is simiar to two other popular efforts well underway. Google has a design language called **[Material Design](http://www.google.com/design/spec/material-design/introduction.html)** and we also have the popular **[Bootstrap](http://getbootstrap.com/components)** user interface components. These consist of CSS & JavaScript to implement some slick UX controls. 

In an effort to make them easier to use in Angular applications, two projects **[Angular Material](https://material.angularjs.org/)** and **[UI Bootstrap](http://angular-ui.github.io/bootstrap/)** aim to provide native Angular directives.  

Microsoft released the [Office UI Fabric](https://blogs.office.com/2015/08/31/introducing-office-ui-fabric-your-key-to-designing-add-ins-for-office/) in September 2015. This UX package contains components, typography and styles that you can use to make your web applicatins look & behave like Office 365, Office clients & SharePoint. Like the two aforementioned projects, this project aims to make it easier to use the Office UI Fabric components this within an Angular application.

## Lightweight Directives

The goal is to create a set of Angular directives based on the Office UI Fabric library provided by Microsoft.

## Customizability

All directives in this project will have externalized markup in the from of templates so users can have control over the implementation of each control.

## Take Only What you Need

Directives don't have complex dependencies on external JavaScript libraries or each other so you only have to take what you need and not more.

## Familiar

As mentioned above, this project is similar to the _Angular Material_ and _UI-Bootstrap_ projects for alternative UX implementations. The markup elements & attributes for the directives should strive to be familiar with users of these other frameworks. When creating a directive in this project, developers should strive to make the API model a similar control in one of these other UX frameworks. 

## Quality & Stability

Directives will work all the time in all browsers. This is the primary reason why each directive will have a comprehensive test suite. Each directive will have unit tests that run on all major browsers: Chrome, Firefox, IE, Safari & Opera. Refer to [Developer Testing](Developer-Testing) for more details on this. 