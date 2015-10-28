# Web Application to Apply Online for Job Using ASP.NET and Aspose.Pdf for .NET
## Introduction
The project is a web application to apply online for job. It converts the user's information into a pdf file and saves it on server.

The project is an ASP.net Web Form Application created in Visual Studio 2008 using .net framework 4.0.
It uses Aspose.pdf library for .net, version 10.9.0. You can download latest aspose.pdf release from [Aspose.pdf for .NET](http://www.aspose.com/community/files/51/.net-components/aspose.pdf-for-.net/default.aspx)

It uses Aspose.pdf library for .net that provides the functionality to generate pdf files.


## How It Works
The project has a web form, containing some input fields, that collects information from the user and saves it in the form of pdf document. There is the option to merge all the pdf applications in one pdf document and add a table of content.

Download latest Aspose.pdf .net library and add its reference in your project.

Create a web form with some input fields. After getting inputs you can use the following code as a help to create pdf file.

### Creating New Document


    `//Creating new document...

    Document doc = new Document();

    //add a new page in the document...

    Aspose.Pdf.Page page = doc.Pages.Add();`


### Adding Table in Page

    `//Create a table and add it in the page.

    Aspose.Pdf.Table table = new Aspose.Pdf.Table();
    
    //setting default column width 

    table.DefaultColumnWidth = "500"; 

    page.Paragraphs.Add(table);


### Create a table row and add cell in the row.


     `//create a new row in the table...

    Aspose.Pdf.Row row = new Aspose.Pdf.Row();

    table.Rows.Add(row);

    //create a new cell in the row...

    Aspose.Pdf.Cell cell = new Aspose.Pdf.Cell();

    row.Cells.Add(cell);`

### Adding Value in Table Cell


    `TextFragment txtFragmanet = new TextFragment("Online Application Form");

     txtFragmanet.TextState.FontSize = 15;

    txtFragmanet.TextState.FontStyle = FontStyles.Bold;

    cell.Paragraphs.Add(txtFragmanet);`


### Adding Watermark

    `//create e new artifact...

    Artifact art = new Artifact(Artifact.ArtifactType.Background, Artifact.ArtifactSubtype.Watermark);

    //get the image to assign to watermark...

    FileStream imageStream = new FileStream(Server.MapPath("~/Images/aspose.jpg"), FileMode.Open);

    //add image to the resources of the page...

    page.Resources.Images.Add(imageStream);

    XImage ximage = page.Resources.Images[page.Resources.Images.Count];

    //set image of the watermark...

    art.SetImage(imageStream);

    //set the position of the watermark on the page...

    art.ArtifactHorizontalAlignment = HorizontalAlignment.Center;

    art.ArtifactVerticalAlignment = VerticalAlignment.Center;

    //wart.Rotation = 45; //to rotate the watermark...

    art.Opacity = 0.1; 

    //add watermark in page

    page.Artifacts.Add(art);`


### Merging All Applications in a Single Document


    `// create new document to save the catalog...

    Document doc = new Document();

    //get the pdf document...

    Document application = new Document(Server.MapPath("~/Uploads/Application.pdf"));

    //merge the pages in catalog document...

    doc.Pages.Add(application.Pages);`

###Creating Table of Content


    `//add TOC page in the document...

    Aspose.Pdf.Page tocPage = doc.Pages.Insert(1);

    // Create object to represent TOC information

    TocInfo tocInfo = new TocInfo();

    TextFragment title = new TextFragment("Table Of Contents");

    title.TextState.FontSize = 20;

    title.TextState.FontStyle = FontStyles.Bold;

    // Set the title for TOC

    tocInfo.Title = title;

    tocPage.TocInfo = tocInfo;`


### Populating Table of Content

Here pdfFiles is the list containing all the application file name.



    `for (int i = 0; i < pdfFiles.Count(); i++)
    {

    // Create Heading object

    Aspose.Pdf.Heading heading2 = new Aspose.Pdf.Heading(1);

    TextSegment segment2 = new TextSegment();

    heading2.TocPage = tocPage;

    heading2.Segments.Add(segment2);

    Aspose.Pdf.Heading heading2 = new Aspose.Pdf.Heading(1);

    TextSegment segment2 = new TextSegment();

    heading2.TocPage = tocPage;

    heading2.Segments.Add(segment2);

    // Specify the destination page for heading object
    heading2.DestinationPage = doc.Pages[i + 2];

    // Destination page
    heading2.Top = doc.Pages[i + 2].Rect.Height;

     // Destination coordinate
    segment2.Text = "Application Form No. " + (i + 1).ToString();

    // Add heading to page containing TOC
    tocPage.Paragraphs.Add(heading2);
    }`


##Aspose.pdf Temporary License


You can get the [Temporary License for 30 days](http://www.aspose.com/purchase/) to avoid evaluation limitations. Place the license file in project directory and add license verification code in your code (uncomment the license verification code in BindData() function in this project).
