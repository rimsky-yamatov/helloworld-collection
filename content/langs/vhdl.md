---
title: "VHDL"
category: "ハードウェア・低水準"
ext: "vhd"
---

~~~~
entity hello is
end entity;

architecture sim of hello is
begin
  process
  begin
    report "Hello, World!";
    wait;
  end process;
end architecture;
~~~~
