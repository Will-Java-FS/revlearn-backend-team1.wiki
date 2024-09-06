Use the Operation Annotation to add details to your routes' Swagger UI documentation.

Example controller method
```    
    @PatchMapping("{programId}/removeCourse/{courseId}")
    @Operation(summary = "Remove a Course from a Program", description = "Remove a course from a program.", tags = {"program"})
    public MessageDTO removeCourseFromProgram(@PathVariable Long programId, @PathVariable Long courseId) {
        return programService.removeCourseFromProgram(programId, courseId);
    }
```

![SwaggerDetails2](https://github.com/user-attachments/assets/f2bb959a-bd8b-46fa-acc0-ebcad8de67bb)
