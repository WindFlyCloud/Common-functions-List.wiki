NSString* htmlString =@" Some html string \n This is some text! ";

NSAttributedString* attrStr = [[NSAttributedStringalloc]initWithData:[htmlStringdataUsingEncoding:NSUnicodeStringEncoding]options:

@{NSDocumentTypeDocumentAttribute: NSHTMLTextDocumentType }documentAttributes:nilerror:nil];

UILabel* myLabel = [[UILabelalloc]initWithFrame:self.view.bounds];

myLabel.attributedText= attrStr;

[self.viewaddSubview:myLabel];

