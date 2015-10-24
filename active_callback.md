![Kirki Toolkit Documentation](https://cloud.githubusercontent.com/assets/588688/10711934/9fe82206-7a93-11e5-8c6b-60e23a031c68.png)

There's an excellent tutorial on using `active_callback` in [Otto's blog](http://ottopress.com/2015/whats-new-with-the-customizer/).

In Kirki you have the option to partially automate that and define field dependencies in fields so that you may control the visibility of a control based on the value of another control. You can do that using the [[required]] argument when defining a field.  
Please note that when you define an `active_callback`, your custom callback will override the `required` argument if you're using it.