```
store = {
    session: {};
    notebooks: {
        <notebookId>: {notebookData}
    },
    pages: {
        user: {
            <pageId>: {<pageData>}
        },
        notebook: {
            <notebookId>: {
                <pageId>: {<pageData>}
            }
        },
        tag: {
            <tagId>: {
                <pageId>: {<pageData>}
            }
        }
    },
    tags: {
        <tagId>: {<tagData>}
    },
    tasks: {
        <taskId>: {<taskData>}
    },
    scratchpad: {<scratchpadData>}
}
```