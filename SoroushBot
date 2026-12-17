<?php
/**
 * SoroushPlus Bot API Class
 * Based on official docs: https://splus.ir
 *
 * @author  (adapted)
 * @version 1.0
 */
class SoroushBot
{
    /** @var string */
    private $token;

    /** @var string */
    private $apiUrl;

    /** @var array|null Raw update data */
    private $data = [];

    /** @var array Last error information */
    private $lastError = [];

    /** @var int Timeout for cURL requests (seconds) */
    private $curlTimeout = 30;

    /** @var bool Enable verbose error reporting */
    private $debug = false;

    public function __construct(string $token, bool $debug = false)
    {
        if (empty($token)) {
            throw new InvalidArgumentException('Bot token cannot be empty.');
        }

        $this->token   = $token;
        $this->apiUrl  = 'https://api.splus.ir/bot' . $token;
        $this->debug   = $debug;
        $this->data    = $this->getData();
    }

    // ---------------------------------------------------------------------
    // Core: Webhook / Update
    // ---------------------------------------------------------------------

    /**
     * Set webhook
     *
     * @param string $url
     * @param array  $params Optional: certificate, ip_address, max_connections,
     *                       allowed_updates, drop_pending_updates
     * @return array
     */
    public function setWebhook(string $url, array $params = []): array
    {
        if (!filter_var($url, FILTER_VALIDATE_URL) || strpos($url, 'https://') !== 0) {
            return $this->errorResponse('URL must be a valid HTTPS URL.');
        }
        $params['url'] = $url;
        return $this->request('setWebhook', $params);
    }

    /**
     * Delete webhook
     *
     * @param bool $dropPendingUpdates
     * @return array
     */
    public function deleteWebhook(bool $dropPendingUpdates = false): array
    {
        return $this->request('deleteWebhook', [
            'drop_pending_updates' => $dropPendingUpdates,
        ]);
    }

    /**
     * Get webhook info
     *
     * @return array
     */
    public function getWebhookInfo(): array
    {
        return $this->request('getWebhookInfo');
    }

    /**
     * Get updates (long polling)
     *
     * @param array $params offset, limit, timeout, allowed_updates
     * @return array
     */
    public function getUpdates(array $params = []): array
    {
        $response = $this->request('getUpdates', $params);
        if ($response['ok'] ?? false) {
            $this->data = $response['result'] ?? [];
        }
        return $response;
    }

    /**
     * Read incoming update payload from php://input
     *
     * @return array|null
     */
    public function getData(): ?array
    {
        $raw = file_get_contents('php://input');
        if ($raw === false || $raw === '') {
            return null;
        }
        $decoded = json_decode($raw, true);
        if (json_last_error() !== JSON_ERROR_NONE) {
            $this->lastError = [
                'type'    => 'json',
                'message' => 'Invalid JSON in request body: ' . json_last_error_msg(),
            ];
            return null;
        }
        return $decoded;
    }

    // ---------------------------------------------------------------------
    // Update getters (safe, with null checks)
    // ---------------------------------------------------------------------

    public function getUpdateId()
    {
        return $this->data['update_id'] ?? null;
    }

    public function isCallbackQuery(): bool
    {
        return isset($this->data['callback_query']);
    }

    public function isMessage(): bool
    {
        return isset($this->data['message']);
    }

    public function isEditedMessage(): bool
    {
        return isset($this->data['edited_message']);
    }

    public function username(): ?string
    {
        return $this->data['callback_query']['from']['username']
            ?? $this->data['message']['from']['username']
            ?? $this->data['edited_message']['from']['username']
            ?? null;
    }

    public function firstName(): ?string
    {
        return $this->data['callback_query']['from']['first_name']
            ?? $this->data['message']['from']['first_name']
            ?? $this->data['edited_message']['from']['first_name']
            ?? null;
    }

    public function lastName(): ?string
    {
        return $this->data['callback_query']['from']['last_name']
            ?? $this->data['message']['from']['last_name']
            ?? $this->data['edited_message']['from']['last_name']
            ?? null;
    }

    public function userId()
    {
        return $this->data['callback_query']['from']['id']
            ?? $this->data['message']['from']['id']
            ?? $this->data['edited_message']['from']['id']
            ?? null;
    }

    public function chatId()
    {
        return $this->data['callback_query']['message']['chat']['id']
            ?? $this->data['message']['chat']['id']
            ?? $this->data['edited_message']['chat']['id']
            ?? null;
    }

    public function chatTitle(): ?string
    {
        return $this->data['callback_query']['message']['chat']['title']
            ?? $this->data['message']['chat']['title']
            ?? $this->data['edited_message']['chat']['title']
            ?? null;
    }

    public function chatType(): ?string
    {
        return $this->data['callback_query']['message']['chat']['type']
            ?? $this->data['message']['chat']['type']
            ?? $this->data['edited_message']['chat']['type']
            ?? null;
    }

    public function messageDate(): ?int
    {
        return $this->data['callback_query']['date']
            ?? $this->data['message']['date']
            ?? $this->data['edited_message']['date']
            ?? null;
    }

    public function messageType(): string
    {
        if ($this->isCallbackQuery()) {
            return 'callback_query';
        }
        if ($this->isEditedMessage()) {
            return 'edited_message';
        }
        if (!$this->isMessage()) {
            return 'null';
        }

        $msg = $this->data['message'];
        foreach ([
            'animation' => 'animation',
            'photo'     => 'photo',
            'video'     => 'video',
            'gif'       => 'gif',
            'audio'     => 'audio',
            'sound'     => 'sound',
            'document'  => 'document',
            'sticker'   => 'sticker',
            'voice'     => 'voice',
            'location'  => 'location',
            'contact'   => 'contact',
            'text'      => 'text',
            'left_chat_member' => 'left_chat_member',
            'new_chat_members' => 'new_chat_members',
            'new_chat_member'  => 'new_chat_members',
            'successful_payment' => 'successful_payment',
        ] as $key => $type) {
            if (array_key_exists($key, $msg)) {
                return $type;
            }
        }
        return 'null';
    }

    public function messageId()
    {
        return $this->data['callback_query']['message']['message_id']
            ?? $this->data['message']['message_id']
            ?? $this->data['edited_message']['message_id']
            ?? null;
    }

    public function replyToMessageId()
    {
        return $this->data['message']['reply_to_message']['message_id']
            ?? $this->data['callback_query']['message']['reply_to_message']['message_id']
            ?? null;
    }

    public function replyToUserId()
    {
        return $this->data['message']['reply_to_message']['from']['id']
            ?? $this->data['message']['reply_to_message']['chat']['id']
            ?? null;
    }

    public function replyToText(): ?string
    {
        return $this->data['message']['reply_to_message']['text']
            ?? $this->data['message']['reply_to_message']['caption']
            ?? null;
    }

    public function text(): ?string
    {
        if (isset($this->data['message']['text'])) {
            return $this->data['message']['text'];
        }
        if (isset($this->data['message']['caption'])) {
            return $this->data['message']['caption'];
        }
        if (isset($this->data['edited_message']['text'])) {
            return $this->data['edited_message']['text'];
        }
        if (isset($this->data['edited_message']['caption'])) {
            return $this->data['edited_message']['caption'];
        }
        return null;
    }

    public function callbackData(): ?string
    {
        return $this->data['callback_query']['data'] ?? null;
    }

    public function callbackQueryId(): ?string
    {
        return $this->data['callback_query']['id'] ?? null;
    }

    public function forwardFromId()
    {
        return $this->data['message']['forward_from_chat']['id']
            ?? $this->data['message']['forward_from']['id']
            ?? null;
    }

    // ---------------------------------------------------------------------
    // Keyboard builders
    // ---------------------------------------------------------------------

    public function buildKeyBoard(
        array $options,
        bool $oneTime = false,
        bool $resize = false,
        bool $selective = true
    ): array {
        return [
            'keyboard'          => $options,
            'one_time_keyboard' => $oneTime,
            'resize_keyboard'   => $resize,
            'selective'         => $selective,
        ];
    }

    public function buildInlineKeyBoard(array $rows): array
    {
        return ['inline_keyboard' => $rows];
    }

    public function buildInlineKeyboardButton(
        string $text,
        string $url = '',
        string $callbackData = '',
        $switchInlineQuery = null,
        $switchInlineQueryCurrentChat = null,
        string $callbackGame = '',
        string $pay = ''
    ): array {
        $btn = ['text' => $text];
        if ($url !== '') {
            $btn['url'] = $url;
        } elseif ($callbackData !== '') {
            $btn['callback_data'] = $callbackData;
        } elseif (!is_null($switchInlineQuery)) {
            $btn['switch_inline_query'] = $switchInlineQuery;
        } elseif (!is_null($switchInlineQueryCurrentChat)) {
            $btn['switch_inline_query_current_chat'] = $switchInlineQueryCurrentChat;
        } elseif ($callbackGame !== '') {
            $btn['callback_game'] = $callbackGame;
        } elseif ($pay !== '') {
            $btn['payload'] = $pay;
        }
        return $btn;
    }

    // ---------------------------------------------------------------------
    // Sending methods
    // ---------------------------------------------------------------------

    public function sendMessage(array $arr): array
    {
        if (!isset($arr['chat_id'], $arr['text'])) {
            return $this->errorResponse('chat_id or text is missing.');
        }
        $arr['text'] = trim($arr['text']);
        return $this->request('sendMessage', $arr);
    }

    public function editMessageText(array $arr): array
    {
        if (!isset($arr['chat_id'], $arr['message_id'], $arr['text'])) {
            return $this->errorResponse('chat_id, message_id or text is missing.');
        }
        $arr['text'] = trim($arr['text']);
        return $this->request('editMessageText', $arr);
    }

    public function deleteMessage(array $arr): array
    {
        if (!isset($arr['chat_id'], $arr['message_id'])) {
            return $this->errorResponse('chat_id or message_id is missing.');
        }
        return $this->request('deleteMessage', $arr);
    }

    public function sendPhoto(array $arr): array
    {
        if (!isset($arr['chat_id'], $arr['photo'])) {
            return $this->errorResponse('chat_id or photo is missing.');
        }
        return $this->request('sendPhoto', $arr);
    }

    public function sendAudio(array $arr): array
    {
        if (!isset($arr['chat_id'], $arr['audio'])) {
            return $this->errorResponse('chat_id or audio is missing.');
        }
        return $this->request('sendAudio', $arr);
    }

    public function sendVideo(array $arr): array
    {
        if (!isset($arr['chat_id'], $arr['video'])) {
            return $this->errorResponse('chat_id or video is missing.');
        }
        return $this->request('sendVideo', $arr);
    }

    public function sendVoice(array $arr): array
    {
        if (!isset($arr['chat_id'], $arr['voice'])) {
            return $this->errorResponse('chat_id or voice is missing.');
        }
        return $this->request('sendVoice', $arr);
    }

    public function sendDocument(array $arr): array
    {
        if (!isset($arr['chat_id'], $arr['document'])) {
            return $this->errorResponse('chat_id or document is missing.');
        }
        return $this->request('sendDocument', $arr);
    }

    public function sendLocation(array $arr): array
    {
        if (!isset($arr['chat_id'], $arr['latitude'], $arr['longitude'])) {
            return $this->errorResponse('chat_id, latitude or longitude is missing.');
        }
        return $this->request('sendLocation', $arr);
    }

    public function sendContact(array $arr): array
    {
        if (!isset($arr['chat_id'], $arr['phone_number'], $arr['first_name'])) {
            return $this->errorResponse('chat_id, phone_number or first_name is missing.');
        }
        return $this->request('sendContact', $arr);
    }

    public function sendChatAction(array $arr): array
    {
        if (!isset($arr['chat_id'], $arr['action'])) {
            return $this->errorResponse('chat_id or action is missing.');
        }
        return $this->request('sendChatAction', $arr);
    }

    public function forwardMessage(array $arr): array
    {
        if (!isset($arr['chat_id'], $arr['from_chat_id'], $arr['message_id'])) {
            return $this->errorResponse('chat_id, from_chat_id or message_id is missing.');
        }
        return $this->request('forwardMessage', $arr);
    }

    public function copyMessage(array $arr): array
    {
        if (!isset($arr['chat_id'], $arr['from_chat_id'], $arr['message_id'])) {
            return $this->errorResponse('chat_id, from_chat_id or message_id is missing.');
        }
        return $this->request('copyMessage', $arr);
    }

    public function answerCallbackQuery(array $arr): array
    {
        if (!isset($arr['callback_query_id'])) {
            return $this->errorResponse('callback_query_id is missing.');
        }
        return $this->request('answerCallbackQuery', $arr);
    }

    public function getFile(array $arr): array
    {
        if (!isset($arr['file_id'])) {
            return $this->errorResponse('file_id is missing.');
        }
        return $this->request('getFile', $arr);
    }

    public function getMe(): array
    {
        return $this->request('getMe');
    }

    public function getChat(array $arr): array
    {
        if (!isset($arr['chat_id'])) {
            return $this->errorResponse('chat_id is missing.');
        }
        return $this->request('getChat', $arr);
    }

    public function setMyCommands(array $arr): array
    {
        if (!isset($arr['commands']) || !is_array($arr['commands'])) {
            return $this->errorResponse('commands array is missing.');
        }
        return $this->request('setMyCommands', $arr);
    }

    public function getMyCommands(array $arr = []): array
    {
        return $this->request('getMyCommands', $arr);
    }

    // ---------------------------------------------------------------------
    // Last error accessor
    // ---------------------------------------------------------------------

    public function getLastError(): array
    {
        return $this->lastError;
    }

    // ---------------------------------------------------------------------
    // Core HTTP request handler with full error management
    // ---------------------------------------------------------------------

    /**
     * Send request to SoroushPlus Bot API.
     *
     * @param string $method
     * @param array  $params
     * @param bool   $multipart Force multipart/form-data (for file uploads)
     * @return array Always returns an array with 'ok' key.
     */
    private function request(string $method, array $params = [], bool $multipart = false): array
    {
        $url = $this->apiUrl . '/' . $method;

        // Detect if any param is an InputFile (resource / CURLFile)
        if (!$multipart) {
            foreach ($params as $v) {
                if ($v instanceof CURLFile) {
                    $multipart = true;
                    break;
                }
            }
        }

        $ch = curl_init();
        $opts = [
            CURLOPT_URL            => $url,
            CURLOPT_RETURNTRANSFER => true,
            CURLOPT_ENCODING       => '',
            CURLOPT_TIMEOUT        => $this->curlTimeout,
            CURLOPT_CONNECTTIMEOUT => 10,
            CURLOPT_SSL_VERIFYPEER => true,
            CURLOPT_SSL_VERIFYHOST => 2,
            CURLOPT_HTTPHEADER     => [],
        ];

        if ($multipart) {
            // multipart/form-data
            $opts[CURLOPT_POST]       = true;
            $opts[CURLOPT_POSTFIELDS] = $params;
        } else {
            // application/json
            $payload = json_encode($params, JSON_UNESCAPED_UNICODE);
            if ($payload === false) {
                $this->lastError = [
                    'type'    => 'json',
                    'message' => 'Failed to encode payload: ' . json_last_error_msg(),
                ];
                return $this->errorResponse('Payload JSON encoding failed.');
            }
            $opts[CURLOPT_CUSTOMREQUEST] = 'POST';
            $opts[CURLOPT_POSTFIELDS]    = $payload;
            $opts[CURLOPT_HTTPHEADER][]  = 'Content-Type: application/json';
        }

        curl_setopt_array($ch, $opts);

        $response = curl_exec($ch);
        $errno    = curl_errno($ch);
        $errmsg   = curl_error($ch);
        $httpCode = curl_getinfo($ch, CURLINFO_HTTP_CODE);
        curl_close($ch);

        // 1) cURL transport error
        if ($errno !== 0) {
            $this->lastError = [
                'type'     => 'curl',
                'errno'    => $errno,
                'message'  => $errmsg,
                'method'   => $method,
            ];
            return $this->errorResponse("cURL Error #{$errno}: {$errmsg}", $errno);
        }

        // 2) Empty response
        if ($response === '' || $response === false) {
            $this->lastError = [
                'type'      => 'empty_response',
                'http_code' => $httpCode,
                'method'    => $method,
            ];
            return $this->errorResponse("Empty response from API (HTTP {$httpCode}).", $httpCode);
        }

        // 3) Decode JSON
        $decoded = json_decode($response, true);
        if (json_last_error() !== JSON_ERROR_NONE || !is_array($decoded)) {
            $this->lastError = [
                'type'      => 'json_decode',
                'http_code' => $httpCode,
                'raw'       => $response,
                'message'   => json_last_error_msg(),
                'method'    => $method,
            ];
            return $this->errorResponse('Invalid JSON response: ' . json_last_error_msg(), $httpCode);
        }

        // 4) API-level error (ok=false)
        if (empty($decoded['ok'])) {
            $this->lastError = [
                'type'        => 'api',
                'http_code'   => $httpCode,
                'error_code'  => $decoded['error_code']  ?? null,
                'description' => $decoded['description'] ?? 'Unknown API error',
                'parameters'  => $decoded['parameters']  ?? null,
                'method'      => $method,
            ];

            // Special handling: rate limit (429) -> retry_after
            if (($decoded['error_code'] ?? 0) === 429
                && isset($decoded['parameters']['retry_after'])) {
                $this->lastError['retry_after'] = (int) $decoded['parameters']['retry_after'];
            }
        }

        // Normalize: make sure 'ok' is boolean
        $decoded['ok'] = !empty($decoded['ok']);

        return $decoded;
    }

    /**
     * Build a standard error response array.
     */
    private function errorResponse(string $description, int $code = 0): array
    {
        $result = [
            'ok'          => false,
            'error_code'  => $code,
            'description' => $description,
        ];
        if ($this->debug) {
            $result['debug'] = $this->lastError;
        }
        return $result;
    }
}
