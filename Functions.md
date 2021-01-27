<div class="markdown-body">
              <p>The framework includes a set of already implemented functions.</p>
<table role="table">
<thead>
<tr>
<th>Name</th>
<th>Description</th>
<th>Usage</th>
<th>Result</th>
</tr>
</thead>
<tbody>
<tr>
<td>Abs</td>
<td>Returns the absolute value of a specified number.</td>
<td>Abs(-1)</td>
<td>1M</td>
</tr>
<tr>
<td>Acos</td>
<td>Returns the angle whose cosine is the specified number.</td>
<td>Acos(1)</td>
<td>0d</td>
</tr>
<tr>
<td>Asin</td>
<td>Returns the angle whose sine is the specified number.</td>
<td>Asin(0)</td>
<td>0d</td>
</tr>
<tr>
<td>Atan</td>
<td>Returns the angle whose tangent is the specified number.</td>
<td>Atan(0)</td>
<td>0d</td>
</tr>
<tr>
<td>Ceiling</td>
<td>Returns the smallest integer greater than or equal to the specified number.</td>
<td>Ceiling(1.5)</td>
<td>2d</td>
</tr>
<tr>
<td>Cos</td>
<td>Returns the cosine of the specified angle.</td>
<td>Cos(0)</td>
<td>1d</td>
</tr>
<tr>
<td>Exp</td>
<td>Returns e raised to the specified power.</td>
<td>Exp(0)</td>
<td>1d</td>
</tr>
<tr>
<td>Floor</td>
<td>Returns the largest integer less than or equal to the specified number.</td>
<td>Floor(1.5)</td>
<td>1d</td>
</tr>
<tr>
<td>IEEERemainder</td>
<td>Returns the remainder resulting from the division of a specified number by another specified number.</td>
<td>IEEERemainder(3, 2)</td>
<td>-1d</td>
</tr>
<tr>
<td>Log</td>
<td>Returns the logarithm of a specified number.</td>
<td>Log(1, 10)</td>
<td>0d</td>
</tr>
<tr>
<td>Log10</td>
<td>Returns the base 10 logarithm of a specified number.</td>
<td>Log10(1)</td>
<td>0d</td>
</tr>
<tr>
<td>Max</td>
<td>Returns the larger of two specified numbers.</td>
<td>Max(1, 2)</td>
<td>2</td>
</tr>
<tr>
<td>Min</td>
<td>Returns the smaller of two numbers.</td>
<td>Min(1, 2)</td>
<td>1</td>
</tr>
<tr>
<td>Pow</td>
<td>Returns a specified number raised to the specified power.</td>
<td>Pow(3, 2)</td>
<td>9d</td>
</tr>
<tr>
<td>Round</td>
<td>Rounds a value to the nearest integer or specified number of decimal places. The mid number behaviour can be changed by using EvaluateOption.RoundAwayFromZero during construction of the Expression object.</td>
<td>Round(3.222, 2)</td>
<td>3.22d</td>
</tr>
<tr>
<td>Sign</td>
<td>Returns a value indicating the sign of a number.</td>
<td>Sign(-10)</td>
<td>-1</td>
</tr>
<tr>
<td>Sin</td>
<td>Returns the sine of the specified angle.</td>
<td>Sin(0)</td>
<td>0d</td>
</tr>
<tr>
<td>Sqrt</td>
<td>Returns the square root of a specified number.</td>
<td>Sqrt(4)</td>
<td>2d</td>
</tr>
<tr>
<td>Tan</td>
<td>Returns the tangent of the specified angle.</td>
<td>Tan(0)</td>
<td>0d</td>
</tr>
<tr>
<td>Truncate</td>
<td>Calculates the integral part of a number.</td>
<td>Truncate(1.7)</td>
<td>1</td>
</tr>
</tbody>
</table>
<p>It also includes other general purpose ones.</p>
<table role="table">
<thead>
<tr>
<th>Name</th>
<th>Description</th>
<th>Usage</th>
<th>Result</th>
</tr>
</thead>
<tbody>
<tr>
<td>in</td>
<td>Returns whether an element is in a set of values.</td>
<td>in(1 + 1, 1, 2, 3)</td>
<td>true</td>
</tr>
<tr>
<td>if</td>
<td>Returns a value based on a condition.</td>
<td>if(3 % 2 = 1, 'value is true', 'value is false')</td>
<td>'value is true'</td>
</tr>
</tbody>
</table>

            </div>