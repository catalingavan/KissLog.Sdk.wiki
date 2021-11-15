KissLog supports various configuration options using the ``KissLogConfiguration.Options`` configuration object.

## AppendExceptionDetails()

Gets executed for every logged ``System.Exception``. The ``string`` result will be appended to the log message.

```csharp
KissLogConfiguration.Options
    .AppendExceptionDetails((Exception ex) =>
    {
        StringBuilder sb = new StringBuilder();

        if (ex is DbEntityValidationException dbException)
        {
            sb.AppendLine("DbEntityValidationException:");
            foreach (var error in dbException.EntityValidationErrors.SelectMany(p => p.ValidationErrors))
            {
                string message = string.Format("Field: {0}, Error: {1}", error.PropertyName, error.ErrorMessage);
                sb.AppendLine(message);
            }
        }

        if (ex is ProductNotFoundException productNotFoundEx)
        {
            sb.AppendLine("ProductNotFoundException:");
            sb.AppendLine("ProductId = " + productNotFoundEx.ProductId);
        }

        return sb.ToString();
    });
```
