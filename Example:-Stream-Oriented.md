# Example of user-defined Write attribute

```Ada
with Ada.Text_IO;
with Ada.Text_IO.Text_Streams;
with Ada.Streams;

procedure Test is

   -- Rename to shorter names
   procedure Put_Line (Item : String := "") renames Ada.Text_IO.Put_Line;
   Output : constant Ada.Text_IO.Text_Streams.Stream_Access := Ada.Text_IO.Text_Streams.Stream (Ada.Text_IO.Current_Output);
   subtype Root_Stream_Type is Ada.Streams.Root_Stream_Type;
   
   type Int is new Integer;
   type Int_Array is array (Integer range <>) of Int;
   
   procedure Print (Stream : not null access Root_Stream_Type'Class; Item : in Int);
   for Int'Write Use Print;
   
   procedure Print (Stream : not null access Root_Stream_Type'Class; Item : in Int) is
   begin
      String'Write (Stream, Item'Image);
   end Print;
   
begin

   Int'Write (Output, 42);
   Put_Line;
   Integer'Write (Output, 42);
   Put_Line;
   Int_Array'Write (Output, (1,2,3,4)); 
   Put_Line;

end Test;
```

```
 42
*000
 1 2 3 4
```

# Extending the `Root_Stream_Type`
The abstract type Root_Stream_Type is the root type of the class of stream types. The types in this class represent different kinds of streams. A new stream type is defined by extending the root type (or some other stream type), overriding the Read and Write operations, and optionally defining additional primitive subprograms, according to the requirements of the particular kind of stream.

```Ada
with Ada.Text_IO;
with Ada.Text_IO.Text_Streams;
with Ada.Streams;

procedure Test2 is

   -- Rename to shorter names
   procedure Put_Line (Item : String := "") renames Ada.Text_IO.Put_Line;
   Output : constant Ada.Text_IO.Text_Streams.Stream_Access := Ada.Text_IO.Text_Streams.Stream (Ada.Text_IO.Current_Output);
   subtype Root_Stream_Type is Ada.Streams.Root_Stream_Type;
   subtype Stream_Element_Array is Ada.Streams.Stream_Element_Array;
   subtype Stream_Element_Offset is Ada.Streams.Stream_Element_Offset;
   
   type Stream_Type is new Root_Stream_Type with record
      
      I : Integer := 0;
   end record;
   
   procedure Read
     (Stream : in out Stream_Type;
      Item   :    out Stream_Element_Array;
      Last   :    out Stream_Element_Offset);
   
   procedure Write
     (Stream : in out Stream_Type;
      Item : in Ada.Streams.Stream_Element_Array);
   
   procedure Read
     (Stream : in out Stream_Type;
      Item   :    out Stream_Element_Array;
      Last   :    out Stream_Element_Offset) is
   begin
      null;
   end;
   
   procedure Write
     (Stream : in out Stream_Type;
      Item : in Stream_Element_Array) is
   begin
      Put_Line ("Write");
      null;
   end;
   
   S : aliased Stream_Type;
   
begin

   Integer'Write (S'Access, 32);

   Put_Line;

end Test2;
```