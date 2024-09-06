Use the Operation Annotation to add details to your routes' Swagger UI documentation.

Example controller method
```    
    @PutMapping("{programId}")
    @Operation(summary = "Update a Program", description = "Update an existing program.", tags = {"program"})
    public ProgramResDTO updateProgram(@PathVariable Long programId, @RequestBody ProgramReqDTO programReqDTO) {
        return programService.updateProgram(programId, programReqDTO);
    }
```

![SwaggerDetails2](https://github.com/user-attachments/assets/f2bb959a-bd8b-46fa-acc0-ebcad8de67bb)
