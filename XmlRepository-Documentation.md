# XmlRepository Documentation

> This implementation is a **prerelease**, please leave feedbacks in [Issues](https://github.com/SharpRepository/SharpRepository/issues) in order to mark as stable

This implementation persist data in Xml files using the library [https://docs.microsoft.com/it-it/dotnet/api/system.xml.serialization.xmlserializer?view=netframework-4.8](System.Xml.Serialization) included in .NET Framework and .NET Core 2 so it doesn't install any addictional nuget package.

## Install

`Install-Package SharpRepository.XmlRepository -Prerelease`

## Configuration

```
{
  "sharpRepository": {
    "repositories": {
      "default": "xml",
      "xml": {
        "factory": "SharpRepository.XmlRepository.XmlConfigRepositoryFactory, SharpRepository.XmlRepository",
        "directory": "xmlDestinationDirectory"
      }
    }
  }
}
```