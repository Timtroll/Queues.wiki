Done action requests
=== Example ===
POST/GET request
url: "/done"
{
	action:		done,
	md5:		ccd648ff6a3af3294871244153b05cc8		(md5 hash for indentify current job)
}

answer

{
	status:			200,								(status according http standard - 200 finished job)
	message:		'Done success',						(last message from executing pipe - for 200 status)
}

or ERROR

{ status:		400 }									(status according http standard - bad request )
{ status:		404 }									(status according http standard - job for done is not exists )
or
{
	status:		503,									(status according http standard)
	reason:		'description of error'
}