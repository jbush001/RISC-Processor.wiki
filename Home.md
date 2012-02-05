# Instruction format

<TABLE FRAME=VOID CELLSPACING=0 COLS=7 RULES=NONE BORDER=0>
	<COLGROUP><COL WIDTH=88><COL WIDTH=127><COL WIDTH=145><COL WIDTH=210><COL WIDTH=127><COL WIDTH=164><COL WIDTH=164></COLGROUP>
	<TBODY>
		<TR>
			<TD WIDTH=88 HEIGHT=18 ALIGN=CENTER><B>Type</B></TD>
			<TD STYLE="border-bottom: 3px solid #000000" COLSPAN=6 WIDTH=937 ALIGN=CENTER><B>Format</B></TD>
			</TR>
		<TR>
			<TD HEIGHT=18 ALIGN=CENTER><B>R</B></TD>
			<TD STYLE="border-top: 3px solid #000000; border-bottom: 3px solid #000000; border-left: 3px solid #000000; border-right: 3px solid #000000" ALIGN=LEFT>opcode (6)</TD>
			<TD STYLE="border-top: 3px solid #000000; border-bottom: 3px solid #000000; border-left: 3px solid #000000; border-right: 3px solid #000000" ALIGN=LEFT>result(5)</TD>
			<TD STYLE="border-top: 3px solid #000000; border-bottom: 3px solid #000000; border-left: 3px solid #000000; border-right: 3px solid #000000" ALIGN=LEFT>op1(5)</TD>
			<TD STYLE="border-top: 3px solid #000000; border-bottom: 3px solid #000000; border-left: 3px solid #000000; border-right: 3px solid #000000" ALIGN=LEFT>op2(5)</TD>
			<TD STYLE="border-top: 3px solid #000000; border-bottom: 3px solid #000000; border-left: 3px solid #000000; border-right: 3px solid #000000" COLSPAN=2 ALIGN=CENTER>unused (11)</TD>
			</TR>
		<TR>
			<TD HEIGHT=18 ALIGN=CENTER><B>I</B></TD>
			<TD STYLE="border-top: 3px solid #000000; border-bottom: 3px solid #000000; border-left: 3px solid #000000; border-right: 3px solid #000000" ALIGN=LEFT>opcode (6)</TD>
			<TD STYLE="border-top: 3px solid #000000; border-bottom: 3px solid #000000; border-left: 3px solid #000000; border-right: 3px solid #000000" ALIGN=LEFT>result(5)</TD>
			<TD STYLE="border-top: 3px solid #000000; border-bottom: 3px solid #000000; border-left: 3px solid #000000; border-right: 3px solid #000000" ALIGN=LEFT>op1(5)</TD>
			<TD STYLE="border-top: 3px solid #000000; border-bottom: 3px solid #000000; border-left: 3px solid #000000; border-right: 3px solid #000000" COLSPAN=3 ALIGN=CENTER>immediate(16)</TD>
			</TR>
		<TR>
			<TD HEIGHT=18 ALIGN=CENTER><B>J</B></TD>
			<TD STYLE="border-top: 3px solid #000000; border-bottom: 3px solid #000000; border-left: 3px solid #000000; border-right: 3px solid #000000" ALIGN=LEFT>opcode (6)</TD>
			<TD STYLE="border-top: 3px solid #000000; border-bottom: 3px solid #000000; border-left: 3px solid #000000; border-right: 3px solid #000000" COLSPAN=5 ALIGN=CENTER>address(26)</TD>
			</TR>
		<TR>
			<TD HEIGHT=18 ALIGN=CENTER><B>O</B></TD>
			<TD STYLE="border-top: 3px solid #000000; border-bottom: 3px solid #000000; border-left: 3px solid #000000; border-right: 3px solid #000000" ALIGN=LEFT>opcode (6)</TD>
			<TD STYLE="border-top: 3px solid #000000; border-bottom: 3px solid #000000; border-left: 3px solid #000000; border-right: 3px solid #000000" COLSPAN=5 ALIGN=CENTER>unused</TD>
			</TR>
</tbody>
</table>



# Instructions
<table>
<tbody>


		<TR>
			<TD HEIGHT=18 ALIGN=LEFT><B>format</B></TD>
			<TD ALIGN=LEFT><B>mnemonic</B></TD>
			<TD ALIGN=LEFT><B>params</B></TD>
			<TD ALIGN=LEFT><B>operation</B></TD>
			<TD ALIGN=LEFT><B>opcode</B></TD>
		</TR>
		<TR>
			<TD HEIGHT=18 ALIGN=CENTER>R</TD>
			<TD ALIGN=LEFT>add</TD>
			<TD ALIGN=LEFT>r1, r2, r3</TD>
			<TD ALIGN=LEFT>r1&lt;= r2 + r3</TD>
			<TD ALIGN=RIGHT SDVAL="0" SDNUM="1033;">0</TD>
		</TR>
		<TR>
			<TD HEIGHT=18 ALIGN=CENTER>I</TD>
			<TD ALIGN=LEFT>add</TD>
			<TD ALIGN=LEFT>r1, r2, #n</TD>
			<TD ALIGN=LEFT>r1 &lt;= r2 + n</TD>
			<TD ALIGN=RIGHT SDVAL="1" SDNUM="1033;">1</TD>
		</TR>
		<TR>
			<TD HEIGHT=18 ALIGN=CENTER>R</TD>
			<TD ALIGN=LEFT>sub</TD>
			<TD ALIGN=LEFT>r1, r2, r3</TD>
			<TD ALIGN=LEFT>r1&lt;= r2 - r3</TD>
			<TD ALIGN=RIGHT SDVAL="2" SDNUM="1033;">2</TD>
		</TR>
		<TR>
			<TD HEIGHT=18 ALIGN=CENTER>I</TD>
			<TD ALIGN=LEFT>sub</TD>
			<TD ALIGN=LEFT>r1, r2, #n</TD>
			<TD ALIGN=LEFT>r1 &lt;= r2 - n</TD>
			<TD ALIGN=RIGHT SDVAL="3" SDNUM="1033;">3</TD>
		</TR>
		<TR>
			<TD HEIGHT=18 ALIGN=CENTER>R</TD>
			<TD ALIGN=LEFT>and</TD>
			<TD ALIGN=LEFT>r1, r2, r3</TD>
			<TD ALIGN=LEFT>r1&lt;= r2 &amp; r3</TD>
			<TD ALIGN=RIGHT SDVAL="4" SDNUM="1033;">4</TD>
		</TR>
		<TR>
			<TD HEIGHT=18 ALIGN=CENTER>I</TD>
			<TD ALIGN=LEFT>and</TD>
			<TD ALIGN=LEFT>r1, r2, #n</TD>
			<TD ALIGN=LEFT>r1 &lt;= r2 &amp; n</TD>
			<TD ALIGN=RIGHT SDVAL="5" SDNUM="1033;">5</TD>
		</TR>
		<TR>
			<TD HEIGHT=18 ALIGN=CENTER>R</TD>
			<TD ALIGN=LEFT>or</TD>
			<TD ALIGN=LEFT>r1, r2, r3</TD>
			<TD ALIGN=LEFT>r1&lt;= r2 | r3</TD>
			<TD ALIGN=RIGHT SDVAL="6" SDNUM="1033;">6</TD>
		</TR>
		<TR>
			<TD HEIGHT=18 ALIGN=CENTER>I</TD>
			<TD ALIGN=LEFT>or</TD>
			<TD ALIGN=LEFT>r1, r2, #n</TD>
			<TD ALIGN=LEFT>r1 &lt;= r2 | n</TD>
			<TD ALIGN=RIGHT SDVAL="7" SDNUM="1033;">7</TD>
		</TR>
		<TR>
			<TD HEIGHT=18 ALIGN=CENTER>R</TD>
			<TD ALIGN=LEFT>xor</TD>
			<TD ALIGN=LEFT>r1, r2, r3</TD>
			<TD ALIGN=LEFT>r1&lt;= r2 ^ r3</TD>
			<TD ALIGN=RIGHT SDVAL="8" SDNUM="1033;">8</TD>
		</TR>
		<TR>
			<TD HEIGHT=18 ALIGN=CENTER>I</TD>
			<TD ALIGN=LEFT>xor</TD>
			<TD ALIGN=LEFT>r1, r2, #n</TD>
			<TD ALIGN=LEFT>r1 &lt;= r2 ^ n</TD>
			<TD ALIGN=RIGHT SDVAL="9" SDNUM="1033;">9</TD>
		</TR>
		<TR>
			<TD HEIGHT=18 ALIGN=CENTER>R</TD>
			<TD ALIGN=LEFT>lsl</TD>
			<TD ALIGN=LEFT>r1, r2, r3</TD>
			<TD ALIGN=LEFT>r1 = r2 &lt;&lt; r3</TD>
			<TD ALIGN=RIGHT SDVAL="10" SDNUM="1033;">10</TD>
		</TR>
		<TR>
			<TD HEIGHT=18 ALIGN=CENTER>I</TD>
			<TD ALIGN=LEFT>lsl</TD>
			<TD ALIGN=LEFT>r1, r2, #n</TD>
			<TD ALIGN=LEFT>r1 = r2 &lt;&lt; n</TD>
			<TD ALIGN=RIGHT SDVAL="11" SDNUM="1033;">11</TD>
		</TR>
		<TR>
			<TD HEIGHT=18 ALIGN=CENTER>R</TD>
			<TD ALIGN=LEFT>lsr</TD>
			<TD ALIGN=LEFT>r1, r2, r3</TD>
			<TD ALIGN=LEFT>r1 = r2 &gt;&gt; r3</TD>
			<TD ALIGN=RIGHT SDVAL="12" SDNUM="1033;">12</TD>
		</TR>
		<TR>
			<TD HEIGHT=18 ALIGN=CENTER>I</TD>
			<TD ALIGN=LEFT>lsr</TD>
			<TD ALIGN=LEFT>r1, r2, #n</TD>
			<TD ALIGN=LEFT>r1 = r3 &gt;&gt; n</TD>
			<TD ALIGN=RIGHT SDVAL="13" SDNUM="1033;">13</TD>
		</TR>
		<TR>
			<TD HEIGHT=18 ALIGN=CENTER>R</TD>
			<TD ALIGN=LEFT>asr</TD>
			<TD ALIGN=LEFT>r1, r2, r3</TD>
			<TD ALIGN=LEFT>r1 = r2 &gt;&gt; r3</TD>
			<TD ALIGN=RIGHT SDVAL="14" SDNUM="1033;">14</TD>
		</TR>
		<TR>
			<TD HEIGHT=18 ALIGN=CENTER>I</TD>
			<TD ALIGN=LEFT>asr</TD>
			<TD ALIGN=LEFT>r1, r2, #n</TD>
			<TD ALIGN=LEFT>r1 = r2 &gt;&gt; n</TD>
			<TD ALIGN=RIGHT SDVAL="15" SDNUM="1033;">15</TD>
		</TR>
		<TR>
			<TD HEIGHT=18 ALIGN=CENTER>R</TD>
			<TD ALIGN=LEFT>slt</TD>
			<TD ALIGN=LEFT>r1, r2, r3</TD>
			<TD ALIGN=LEFT>r1 &lt;= r2 &lt; r3</TD>
			<TD ALIGN=RIGHT SDVAL="16" SDNUM="1033;">16</TD>
		</TR>
		<TR>
			<TD HEIGHT=18 ALIGN=CENTER>I</TD>
			<TD ALIGN=LEFT>slt</TD>
			<TD ALIGN=LEFT>r1, r2, #n</TD>
			<TD ALIGN=LEFT>r1 &lt;= r2 &lt; n</TD>
			<TD ALIGN=RIGHT SDVAL="17" SDNUM="1033;">17</TD>
		</TR>
		<TR>
			<TD HEIGHT=18 ALIGN=CENTER>R</TD>
			<TD ALIGN=LEFT>sgt</TD>
			<TD ALIGN=LEFT>r1, r2, r3</TD>
			<TD ALIGN=LEFT>r1 &lt;= r2 &gt; r3</TD>
			<TD ALIGN=RIGHT SDVAL="18" SDNUM="1033;">18</TD>
		</TR>
		<TR>
			<TD HEIGHT=18 ALIGN=CENTER>I</TD>
			<TD ALIGN=LEFT>sgt</TD>
			<TD ALIGN=LEFT>r1, r2, #n</TD>
			<TD ALIGN=LEFT>r1 &lt;= r2 &gt; n</TD>
			<TD ALIGN=RIGHT SDVAL="19" SDNUM="1033;">19</TD>
		</TR>
		<TR>
			<TD HEIGHT=18 ALIGN=CENTER>I</TD>
			<TD ALIGN=LEFT>loadw</TD>
			<TD ALIGN=LEFT>r1, n(r2)</TD>
			<TD ALIGN=LEFT>r1 &lt;= mem[r2 + n]</TD>
			<TD ALIGN=RIGHT SDVAL="35" SDNUM="1033;">35</TD>
		</TR>
		<TR>
			<TD HEIGHT=18 ALIGN=CENTER>I</TD>
			<TD ALIGN=LEFT>loads</TD>
			<TD ALIGN=LEFT>r1, n(r2)</TD>
			<TD ALIGN=LEFT>r1 &lt;= mem[r2 + n]</TD>
			<TD ALIGN=RIGHT SDVAL="38" SDNUM="1033;">38</TD>
		</TR>
		<TR>
			<TD HEIGHT=18 ALIGN=CENTER>I</TD>
			<TD ALIGN=LEFT>loadsu</TD>
			<TD ALIGN=LEFT>r1, n(r2)</TD>
			<TD ALIGN=LEFT>r1 &lt;= mem[r2 + n]</TD>
			<TD ALIGN=RIGHT SDVAL="34" SDNUM="1033;">34</TD>
		</TR>
		<TR>
			<TD HEIGHT=18 ALIGN=CENTER>I</TD>
			<TD ALIGN=LEFT>loadb</TD>
			<TD ALIGN=LEFT>r1, n(r2)</TD>
			<TD ALIGN=LEFT>r1 &lt;= mem[r2 + n]</TD>
			<TD ALIGN=RIGHT SDVAL="37" SDNUM="1033;">37</TD>
		</TR>
		<TR>
			<TD HEIGHT=18 ALIGN=CENTER>I</TD>
			<TD ALIGN=LEFT>loadbu</TD>
			<TD ALIGN=LEFT>r1, n(r2)</TD>
			<TD ALIGN=LEFT>r1 &lt;= mem[r2 + n]</TD>
			<TD ALIGN=RIGHT SDVAL="33" SDNUM="1033;">33</TD>
		</TR>
		<TR>
			<TD HEIGHT=18 ALIGN=CENTER>I</TD>
			<TD ALIGN=LEFT>storew</TD>
			<TD ALIGN=LEFT>r1, n(r2)</TD>
			<TD ALIGN=LEFT>mem[r2 + n] &lt;= r1</TD>
			<TD ALIGN=RIGHT SDVAL="43" SDNUM="1033;">43</TD>
		</TR>
		<TR>
			<TD HEIGHT=18 ALIGN=CENTER>I</TD>
			<TD ALIGN=LEFT>stores</TD>
			<TD ALIGN=LEFT>r1, n(r2)</TD>
			<TD ALIGN=LEFT>mem[r2 + n] &lt;= r1</TD>
			<TD ALIGN=RIGHT SDVAL="42" SDNUM="1033;">42</TD>
		</TR>
		<TR>
			<TD HEIGHT=18 ALIGN=CENTER>I</TD>
			<TD ALIGN=LEFT>storeb</TD>
			<TD ALIGN=LEFT>r1, n(r2)</TD>
			<TD ALIGN=LEFT>mem[r2 + n] &lt;= r1</TD>
			<TD ALIGN=RIGHT SDVAL="41" SDNUM="1033;">41</TD>
		</TR>
		<TR>
			<TD HEIGHT=21 ALIGN=CENTER>I</TD>
			<TD ALIGN=LEFT>beqz</TD>
			<TD ALIGN=LEFT>r1, n</TD>
			<TD ALIGN=LEFT>if r1 == 0 PC &lt;= PC + n</TD>
			<TD ALIGN=RIGHT SDVAL="48" SDNUM="1033;">48</TD>
		</TR>
		<TR>
			<TD HEIGHT=21 ALIGN=CENTER>I</TD>
			<TD ALIGN=LEFT>bnez</TD>
			<TD ALIGN=LEFT>r1, n</TD>
			<TD ALIGN=LEFT>if r1 != 0 PC &lt;= PC + n</TD>
			<TD ALIGN=RIGHT SDVAL="49" SDNUM="1033;">49</TD>
		</TR>
		<TR>
			<TD HEIGHT=21 ALIGN=CENTER>J</TD>
			<TD ALIGN=LEFT>call</TD>
			<TD ALIGN=LEFT>n</TD>
			<TD ALIGN=LEFT>LR = PC, PC &lt;= n</TD>
			<TD ALIGN=RIGHT SDVAL="50" SDNUM="1033;">50</TD>
		</TR>
		<TR>
			<TD HEIGHT=21 ALIGN=CENTER>R</TD>
			<TD ALIGN=LEFT>call</TD>
			<TD ALIGN=LEFT>r1</TD>
			<TD ALIGN=LEFT>lr=PC, PC&lt;=r1</TD>
			<TD ALIGN=RIGHT SDVAL="51" SDNUM="1033;">51</TD>
		</TR>
		<TR>
			<TD HEIGHT=18 ALIGN=CENTER>O</TD>
			<TD ALIGN=LEFT>halt</TD>
			<TD ALIGN=LEFT><BR></TD>
			<TD ALIGN=LEFT><BR></TD>
			<TD ALIGN=RIGHT SDVAL="62" SDNUM="1033;">62</TD>
		</TR>
		<TR>
			<TD HEIGHT=21 ALIGN=CENTER>R</TD>
			<TD ALIGN=LEFT>rdctl</TD>
			<TD ALIGN=LEFT>r1, cr1</TD>
			<TD ALIGN=LEFT>r1 &lt;= cr1</TD>
			<TD ALIGN=RIGHT SDVAL="52" SDNUM="1033;">52</TD>
		</TR>
		<TR>
			<TD HEIGHT=21 ALIGN=CENTER>R</TD>
			<TD ALIGN=LEFT>wrctl</TD>
			<TD ALIGN=LEFT>cr1, r1</TD>
			<TD ALIGN=LEFT>cr1 &lt;= r1</TD>
			<TD ALIGN=RIGHT SDVAL="53" SDNUM="1033;">53</TD>
		</TR>
		<TR>
			<TD HEIGHT=21 ALIGN=CENTER>O</TD>
			<TD ALIGN=LEFT>rfi</TD>
			<TD ALIGN=LEFT><BR></TD>
			<TD ALIGN=LEFT>PC &lt;= cr1, cr0 |= 1</TD>
			<TD ALIGN=RIGHT SDVAL="56" SDNUM="1033;">56</TD>
		</TR>
	</TBODY>
</TABLE>

# Opcodes
<TABLE FRAME=VOID CELLSPACING=0 COLS=8 RULES=NONE BORDER=0>
	<COLGROUP><COL WIDTH=109><COL WIDTH=30><COL WIDTH=30><COL WIDTH=30><COL WIDTH=30><COL WIDTH=30><COL WIDTH=30><COL WIDTH=109></COLGROUP>
	<TBODY>
		<TR>
			<TD WIDTH=109 HEIGHT=18 ALIGN=LEFT><B>Arithmetic</B></TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" WIDTH=30 ALIGN=RIGHT SDVAL="0" SDNUM="1033;">0</TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" COLSPAN=4 WIDTH=119 ALIGN=CENTER>op</TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" WIDTH=30 ALIGN=LEFT>I</TD>
			<TD WIDTH=109 ALIGN=LEFT><BR></TD>
		</TR>
		<TR>
			<TD HEIGHT=18 ALIGN=LEFT>add</TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="0" SDNUM="1033;"><B>0</B></TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="0" SDNUM="1033;">0</TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="0" SDNUM="1033;">0</TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="0" SDNUM="1033;">0</TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="0" SDNUM="1033;">0</TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=LEFT>x</TD>
			<TD ALIGN=RIGHT SDVAL="0" SDNUM="1033;">0</TD>
		</TR>
		<TR>
			<TD HEIGHT=18 ALIGN=LEFT>sub</TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="0" SDNUM="1033;"><B>0</B></TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="0" SDNUM="1033;">0</TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="0" SDNUM="1033;">0</TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="0" SDNUM="1033;">0</TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="1" SDNUM="1033;">1</TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=LEFT>x</TD>
			<TD ALIGN=RIGHT SDVAL="2" SDNUM="1033;">2</TD>
		</TR>
		<TR>
			<TD HEIGHT=18 ALIGN=LEFT>and</TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="0" SDNUM="1033;"><B>0</B></TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="0" SDNUM="1033;">0</TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="0" SDNUM="1033;">0</TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="1" SDNUM="1033;">1</TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="0" SDNUM="1033;">0</TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=LEFT>x</TD>
			<TD ALIGN=RIGHT SDVAL="4" SDNUM="1033;">4</TD>
		</TR>
		<TR>
			<TD HEIGHT=18 ALIGN=LEFT>or</TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="0" SDNUM="1033;"><B>0</B></TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="0" SDNUM="1033;">0</TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="0" SDNUM="1033;">0</TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="1" SDNUM="1033;">1</TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="1" SDNUM="1033;">1</TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=LEFT>x</TD>
			<TD ALIGN=RIGHT SDVAL="6" SDNUM="1033;">6</TD>
		</TR>
		<TR>
			<TD HEIGHT=18 ALIGN=LEFT>xor</TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="0" SDNUM="1033;"><B>0</B></TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="0" SDNUM="1033;">0</TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="1" SDNUM="1033;">1</TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="0" SDNUM="1033;">0</TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="0" SDNUM="1033;">0</TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=LEFT>x</TD>
			<TD ALIGN=RIGHT SDVAL="8" SDNUM="1033;">8</TD>
		</TR>
		<TR>
			<TD HEIGHT=18 ALIGN=LEFT>lsl</TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="0" SDNUM="1033;"><B>0</B></TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="0" SDNUM="1033;">0</TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="1" SDNUM="1033;">1</TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="0" SDNUM="1033;">0</TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="1" SDNUM="1033;">1</TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=LEFT>x</TD>
			<TD ALIGN=RIGHT SDVAL="10" SDNUM="1033;">10</TD>
		</TR>
		<TR>
			<TD HEIGHT=18 ALIGN=LEFT>lsr</TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="0" SDNUM="1033;"><B>0</B></TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="0" SDNUM="1033;">0</TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="1" SDNUM="1033;">1</TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="1" SDNUM="1033;">1</TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="0" SDNUM="1033;">0</TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=LEFT>x</TD>
			<TD ALIGN=RIGHT SDVAL="12" SDNUM="1033;">12</TD>
		</TR>
		<TR>
			<TD HEIGHT=18 ALIGN=LEFT>asr</TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="0" SDNUM="1033;"><B>0</B></TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="0" SDNUM="1033;">0</TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="1" SDNUM="1033;">1</TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="1" SDNUM="1033;">1</TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="1" SDNUM="1033;">1</TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=LEFT>x</TD>
			<TD ALIGN=RIGHT SDVAL="14" SDNUM="1033;">14</TD>
		</TR>
		<TR>
			<TD HEIGHT=18 ALIGN=LEFT>slt</TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="0" SDNUM="1033;"><B>0</B></TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="1" SDNUM="1033;">1</TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="0" SDNUM="1033;">0</TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="0" SDNUM="1033;">0</TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="0" SDNUM="1033;">0</TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=LEFT>x</TD>
			<TD ALIGN=RIGHT SDVAL="16" SDNUM="1033;">16</TD>
		</TR>
		<TR>
			<TD HEIGHT=18 ALIGN=LEFT>sgt</TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="0" SDNUM="1033;"><B>0</B></TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="1" SDNUM="1033;">1</TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="0" SDNUM="1033;">0</TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="0" SDNUM="1033;">0</TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="1" SDNUM="1033;">1</TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=LEFT>x</TD>
			<TD ALIGN=RIGHT SDVAL="18" SDNUM="1033;">18</TD>
		</TR>
		<TR>
			<TD HEIGHT=18 ALIGN=LEFT><BR></TD>
			<TD ALIGN=LEFT><BR></TD>
			<TD ALIGN=LEFT><BR></TD>
			<TD ALIGN=LEFT><BR></TD>
			<TD ALIGN=LEFT><BR></TD>
			<TD ALIGN=LEFT><BR></TD>
			<TD ALIGN=LEFT><BR></TD>
			<TD ALIGN=LEFT><BR></TD>
		</TR>
		<TR>
			<TD HEIGHT=18 ALIGN=LEFT><B>Load</B></TD>
			<TD ALIGN=LEFT><BR></TD>
			<TD ALIGN=LEFT><BR></TD>
			<TD ALIGN=LEFT><BR></TD>
			<TD STYLE="border-bottom: 1px solid #000000" ALIGN=LEFT><B>SX</B></TD>
			<TD STYLE="border-bottom: 1px solid #000000" COLSPAN=2 ALIGN=CENTER><B>size</B></TD>
			<TD ALIGN=LEFT><BR></TD>
		</TR>
		<TR>
			<TD HEIGHT=18 ALIGN=LEFT>loadw</TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="1" SDNUM="1033;"><B>1</B></TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="0" SDNUM="1033;"><B>0</B></TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="0" SDNUM="1033;"><B>0</B></TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="0" SDNUM="1033;">0</TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="1" SDNUM="1033;">1</TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="1" SDNUM="1033;">1</TD>
			<TD ALIGN=RIGHT SDVAL="35" SDNUM="1033;">35</TD>
		</TR>
		<TR>
			<TD HEIGHT=18 ALIGN=LEFT>loads</TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="1" SDNUM="1033;"><B>1</B></TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="0" SDNUM="1033;"><B>0</B></TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="0" SDNUM="1033;"><B>0</B></TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="1" SDNUM="1033;">1</TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="1" SDNUM="1033;">1</TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="0" SDNUM="1033;">0</TD>
			<TD ALIGN=RIGHT SDVAL="38" SDNUM="1033;">38</TD>
		</TR>
		<TR>
			<TD HEIGHT=18 ALIGN=LEFT>loadsu</TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="1" SDNUM="1033;"><B>1</B></TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="0" SDNUM="1033;"><B>0</B></TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="0" SDNUM="1033;"><B>0</B></TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="0" SDNUM="1033;">0</TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="1" SDNUM="1033;">1</TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="0" SDNUM="1033;">0</TD>
			<TD ALIGN=RIGHT SDVAL="34" SDNUM="1033;">34</TD>
		</TR>
		<TR>
			<TD HEIGHT=18 ALIGN=LEFT>loadb</TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="1" SDNUM="1033;"><B>1</B></TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="0" SDNUM="1033;"><B>0</B></TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="0" SDNUM="1033;"><B>0</B></TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="1" SDNUM="1033;">1</TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="0" SDNUM="1033;">0</TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="1" SDNUM="1033;">1</TD>
			<TD ALIGN=RIGHT SDVAL="37" SDNUM="1033;">37</TD>
		</TR>
		<TR>
			<TD HEIGHT=18 ALIGN=LEFT>loadbu</TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="1" SDNUM="1033;"><B>1</B></TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="0" SDNUM="1033;"><B>0</B></TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="0" SDNUM="1033;"><B>0</B></TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="0" SDNUM="1033;">0</TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="0" SDNUM="1033;">0</TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="1" SDNUM="1033;">1</TD>
			<TD ALIGN=RIGHT SDVAL="33" SDNUM="1033;">33</TD>
		</TR>
		<TR>
			<TD HEIGHT=18 ALIGN=LEFT><BR></TD>
			<TD ALIGN=LEFT><BR></TD>
			<TD ALIGN=LEFT><BR></TD>
			<TD ALIGN=LEFT><BR></TD>
			<TD ALIGN=LEFT><BR></TD>
			<TD ALIGN=LEFT><BR></TD>
			<TD ALIGN=LEFT><BR></TD>
			<TD ALIGN=LEFT><BR></TD>
		</TR>
		<TR>
			<TD HEIGHT=18 ALIGN=LEFT><B>Store</B></TD>
			<TD ALIGN=LEFT><BR></TD>
			<TD ALIGN=LEFT><BR></TD>
			<TD ALIGN=LEFT><BR></TD>
			<TD ALIGN=LEFT><BR></TD>
			<TD STYLE="border-bottom: 1px solid #000000" COLSPAN=2 ALIGN=CENTER><B>size</B></TD>
			<TD ALIGN=LEFT><BR></TD>
		</TR>
		<TR>
			<TD HEIGHT=18 ALIGN=LEFT>storew</TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="1" SDNUM="1033;"><B>1</B></TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="0" SDNUM="1033;"><B>0</B></TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="1" SDNUM="1033;"><B>1</B></TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="0" SDNUM="1033;"><B>0</B></TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="1" SDNUM="1033;">1</TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="1" SDNUM="1033;">1</TD>
			<TD ALIGN=RIGHT SDVAL="43" SDNUM="1033;">43</TD>
		</TR>
		<TR>
			<TD HEIGHT=18 ALIGN=LEFT>stores</TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="1" SDNUM="1033;"><B>1</B></TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="0" SDNUM="1033;"><B>0</B></TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="1" SDNUM="1033;"><B>1</B></TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="0" SDNUM="1033;"><B>0</B></TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="1" SDNUM="1033;">1</TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="0" SDNUM="1033;">0</TD>
			<TD ALIGN=RIGHT SDVAL="42" SDNUM="1033;">42</TD>
		</TR>
		<TR>
			<TD HEIGHT=18 ALIGN=LEFT>storeb</TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="1" SDNUM="1033;"><B>1</B></TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="0" SDNUM="1033;"><B>0</B></TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="1" SDNUM="1033;"><B>1</B></TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="0" SDNUM="1033;"><B>0</B></TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="0" SDNUM="1033;">0</TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="1" SDNUM="1033;">1</TD>
			<TD ALIGN=RIGHT SDVAL="41" SDNUM="1033;">41</TD>
		</TR>
		<TR>
			<TD HEIGHT=18 ALIGN=LEFT><BR></TD>
			<TD ALIGN=LEFT><B><BR></B></TD>
			<TD ALIGN=LEFT><B><BR></B></TD>
			<TD ALIGN=LEFT><B><BR></B></TD>
			<TD ALIGN=LEFT><B><BR></B></TD>
			<TD ALIGN=LEFT><BR></TD>
			<TD ALIGN=LEFT><BR></TD>
			<TD ALIGN=LEFT><BR></TD>
		</TR>
		<TR>
			<TD HEIGHT=18 ALIGN=LEFT><B>Branch</B></TD>
			<TD ALIGN=LEFT><BR></TD>
			<TD ALIGN=LEFT><BR></TD>
			<TD ALIGN=LEFT><BR></TD>
			<TD ALIGN=LEFT><BR></TD>
			<TD ALIGN=LEFT><BR></TD>
			<TD ALIGN=LEFT><BR></TD>
			<TD ALIGN=LEFT><BR></TD>
		</TR>
		<TR>
			<TD HEIGHT=18 ALIGN=LEFT>beqz</TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="1" SDNUM="1033;"><B>1</B></TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="1" SDNUM="1033;"><B>1</B></TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="0" SDNUM="1033;"><B>0</B></TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="0" SDNUM="1033;"><B>0</B></TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="0" SDNUM="1033;"><B>0</B></TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="0" SDNUM="1033;">0</TD>
			<TD ALIGN=RIGHT SDVAL="48" SDNUM="1033;">48</TD>
		</TR>
		<TR>
			<TD HEIGHT=18 ALIGN=LEFT>bnez</TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="1" SDNUM="1033;"><B>1</B></TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="1" SDNUM="1033;"><B>1</B></TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="0" SDNUM="1033;"><B>0</B></TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="0" SDNUM="1033;"><B>0</B></TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="0" SDNUM="1033;"><B>0</B></TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="1" SDNUM="1033;">1</TD>
			<TD ALIGN=RIGHT SDVAL="49" SDNUM="1033;">49</TD>
		</TR>
		<TR>
			<TD HEIGHT=18 ALIGN=LEFT><BR></TD>
			<TD ALIGN=LEFT><B><BR></B></TD>
			<TD ALIGN=LEFT><B><BR></B></TD>
			<TD ALIGN=LEFT><B><BR></B></TD>
			<TD ALIGN=LEFT><B><BR></B></TD>
			<TD ALIGN=LEFT><B><BR></B></TD>
			<TD ALIGN=LEFT><BR></TD>
			<TD ALIGN=LEFT><BR></TD>
		</TR>
		<TR>
			<TD HEIGHT=18 ALIGN=LEFT><B>Call</B></TD>
			<TD ALIGN=LEFT><BR></TD>
			<TD ALIGN=LEFT><BR></TD>
			<TD ALIGN=LEFT><BR></TD>
			<TD ALIGN=LEFT><BR></TD>
			<TD ALIGN=LEFT><BR></TD>
			<TD ALIGN=LEFT><BR></TD>
			<TD ALIGN=LEFT><BR></TD>
		</TR>
		<TR>
			<TD HEIGHT=18 ALIGN=LEFT>call addr</TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="1" SDNUM="1033;"><B>1</B></TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="1" SDNUM="1033;"><B>1</B></TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="0" SDNUM="1033;"><B>0</B></TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="0" SDNUM="1033;"><B>0</B></TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="1" SDNUM="1033;"><B>1</B></TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="0" SDNUM="1033;">0</TD>
			<TD ALIGN=RIGHT SDVAL="50" SDNUM="1033;">50</TD>
		</TR>
		<TR>
			<TD HEIGHT=18 ALIGN=LEFT>call r1</TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="1" SDNUM="1033;"><B>1</B></TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="1" SDNUM="1033;"><B>1</B></TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="0" SDNUM="1033;"><B>0</B></TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="0" SDNUM="1033;"><B>0</B></TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="1" SDNUM="1033;"><B>1</B></TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="1" SDNUM="1033;">1</TD>
			<TD ALIGN=RIGHT SDVAL="51" SDNUM="1033;">51</TD>
		</TR>
		<TR>
			<TD HEIGHT=18 ALIGN=LEFT><BR></TD>
			<TD ALIGN=LEFT><B><BR></B></TD>
			<TD ALIGN=LEFT><B><BR></B></TD>
			<TD ALIGN=LEFT><B><BR></B></TD>
			<TD ALIGN=LEFT><B><BR></B></TD>
			<TD ALIGN=LEFT><B><BR></B></TD>
			<TD ALIGN=LEFT><B><BR></B></TD>
			<TD ALIGN=LEFT><BR></TD>
		</TR>
		<TR>
			<TD HEIGHT=18 ALIGN=LEFT><B>Control Reg</B></TD>
			<TD ALIGN=LEFT><B><BR></B></TD>
			<TD ALIGN=LEFT><B><BR></B></TD>
			<TD ALIGN=LEFT><B><BR></B></TD>
			<TD ALIGN=LEFT><B><BR></B></TD>
			<TD ALIGN=LEFT><B><BR></B></TD>
			<TD ALIGN=LEFT><B><BR></B></TD>
			<TD ALIGN=LEFT><BR></TD>
		</TR>
		<TR>
			<TD HEIGHT=18 ALIGN=LEFT>rdctl</TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="1" SDNUM="1033;"><B>1</B></TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="1" SDNUM="1033;"><B>1</B></TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="0" SDNUM="1033;"><B>0</B></TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="1" SDNUM="1033;"><B>1</B></TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="0" SDNUM="1033;"><B>0</B></TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000" ALIGN=RIGHT SDVAL="0" SDNUM="1033;"><B>0</B></TD>
			<TD ALIGN=RIGHT SDVAL="52" SDNUM="1033;">52</TD>
		</TR>
		<TR>
			<TD HEIGHT=18 ALIGN=LEFT>wrctl</TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="1" SDNUM="1033;"><B>1</B></TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="1" SDNUM="1033;"><B>1</B></TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="0" SDNUM="1033;"><B>0</B></TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="1" SDNUM="1033;"><B>1</B></TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="0" SDNUM="1033;"><B>0</B></TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000" ALIGN=RIGHT SDVAL="1" SDNUM="1033;"><B>1</B></TD>
			<TD ALIGN=RIGHT SDVAL="53" SDNUM="1033;">53</TD>
		</TR>
		<TR>
			<TD HEIGHT=18 ALIGN=LEFT><BR></TD>
			<TD ALIGN=LEFT><B><BR></B></TD>
			<TD ALIGN=LEFT><B><BR></B></TD>
			<TD ALIGN=LEFT><B><BR></B></TD>
			<TD ALIGN=LEFT><B><BR></B></TD>
			<TD ALIGN=LEFT><B><BR></B></TD>
			<TD ALIGN=LEFT><B><BR></B></TD>
			<TD ALIGN=LEFT><BR></TD>
		</TR>
		<TR>
			<TD HEIGHT=18 ALIGN=LEFT><BR></TD>
			<TD ALIGN=LEFT><B><BR></B></TD>
			<TD ALIGN=LEFT><B><BR></B></TD>
			<TD ALIGN=LEFT><B><BR></B></TD>
			<TD ALIGN=LEFT><B><BR></B></TD>
			<TD ALIGN=LEFT><B><BR></B></TD>
			<TD ALIGN=LEFT><B><BR></B></TD>
			<TD ALIGN=LEFT><BR></TD>
		</TR>
		<TR>
			<TD HEIGHT=18 ALIGN=LEFT><B>Misc</B></TD>
			<TD ALIGN=LEFT><BR></TD>
			<TD ALIGN=LEFT><BR></TD>
			<TD ALIGN=LEFT><BR></TD>
			<TD ALIGN=LEFT><BR></TD>
			<TD ALIGN=LEFT><BR></TD>
			<TD ALIGN=LEFT><BR></TD>
			<TD ALIGN=LEFT><BR></TD>
		</TR>
		<TR>
			<TD HEIGHT=18 ALIGN=LEFT>halt</TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="1" SDNUM="1033;"><B>1</B></TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="1" SDNUM="1033;"><B>1</B></TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="1" SDNUM="1033;"><B>1</B></TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="1" SDNUM="1033;"><B>1</B></TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="1" SDNUM="1033;"><B>1</B></TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="0" SDNUM="1033;"><B>0</B></TD>
			<TD ALIGN=RIGHT SDVAL="62" SDNUM="1033;">62</TD>
		</TR>
		<TR>
			<TD HEIGHT=18 ALIGN=LEFT>rfi</TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="1" SDNUM="1033;"><B>1</B></TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="1" SDNUM="1033;"><B>1</B></TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="1" SDNUM="1033;"><B>1</B></TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="0" SDNUM="1033;"><B>0</B></TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="0" SDNUM="1033;"><B>0</B></TD>
			<TD STYLE="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="0" SDNUM="1033;"><B>0</B></TD>
			<TD STYLE="border-left: 1px solid #000000; border-right: 1px solid #000000" ALIGN=RIGHT SDVAL="56" SDNUM="1033;">56</TD>
		</TR>
	</TBODY>
</TABLE>
