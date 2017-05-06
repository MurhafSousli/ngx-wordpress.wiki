Use **WpService** to get a single post by ID, here is a basic example

```ts
constructor(public wp: WpService) { }

ngOnInit() {
   this.wp.model().posts().get(215).subscribe((res: ModelResponse) => {
      // Handle the response here
   });
}
```
___
### Model Service Options:

```ts
 model = <ModelService>wp.model().endpoint(endpoint);

 model.get(id, args?)  // get a single post by id, query arguments is optional
```