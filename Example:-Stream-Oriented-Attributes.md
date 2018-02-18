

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