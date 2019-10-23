# Student
    {
      passId: number;
      name: string;
      surname: string;
    }
Used in a table of relations passid <-> full name

***

# Visitor
    {
      passId: number;
      name?: string;
      surname?: string;
      isoDate: string;
    }
Note that here we need to save passid and name again because we don't want to keep relations after attendant has been regisered.

***

# WS instant message (in development)
    {
      type: "hardware | visitor | passid | student";
      payload: any; // Depends on type
    }