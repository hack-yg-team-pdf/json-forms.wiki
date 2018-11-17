Have a look at [Data Store](https://jsonforms.io/docs/store)

`
<div>
  <JsonForms schema={personSchema}
             uischema={personUISchema}
             path='person'
  />
  <JsonForms schema={addressSchema}
             uischema={addressUISchema}
             path='address'
  />
</div>
`

If we update the schema var being passed, we could have a new form. It might require some refresh?